# Best practices we identified for building CKAN extensions

We maintain a few generic CKAN extensions. An outside review of one of them showed that we had built several things
our own way where CKAN already had a way. So we went back to CKAN's source for 2.10, 2.11 and 2.12, and to a few
well-kept extensions (ckanext-dcat, ckanext-scheming, ckanext-harvest, ckanext-xloader, ckanext-pages,
ckanext-spatial), to see how they do it. This is what we found.

This is a living list. It will grow as we learn more, and some of it may be wrong. Corrections and additions are
welcome as issues or pull requests (see [CONTRIBUTING.md](CONTRIBUTING.md)).

Each practice links to the place in CKAN's source or in an extension that shows it. CKAN links point to the
`ckan-2.12.1` tag unless another version is named. Extension links point to a tag or a commit, so the line numbers
stay right.

Maintained by Björn Hagström.

## Contents

- [Every change is an action, with an auth function of the same name](#every-change-is-an-action-with-an-auth-function-of-the-same-name)
- [Views read the form, call the action and show the errors](#views-read-the-form-call-the-action-and-show-the-errors)
- [Use `ckan.plugins.toolkit`, and list any exception with a reason](#use-ckanpluginstoolkit-and-list-any-exception-with-a-reason)
- [Interfaces between extensions](#interfaces-between-extensions)
- [Reach another extension through its actions](#reach-another-extension-through-its-actions)
- [Declare every config option, with a type and a default](#declare-every-config-option-with-a-type-and-a-default)
- [Settings a sysadmin edits at runtime](#settings-a-sysadmin-edits-at-runtime)
- [Nested action calls get a fresh context](#nested-action-calls-get-a-fresh-context)
- [Background jobs: `toolkit.enqueue_job`, and store the result yourself](#background-jobs-toolkitenqueue_job-and-store-the-result-yourself)
- [Redis keys include the site id](#redis-keys-include-the-site-id)
- [Prefix template helpers; load JavaScript through webassets](#prefix-template-helpers-load-javascript-through-webassets)
- [CSRF on your own forms](#csrf-on-your-own-forms)
- [Lists of what a user may edit follow `package_update`, and never show more than they may read](#lists-of-what-a-user-may-edit-follow-package_update-and-never-show-more-than-they-may-read)
- [Tests: CKAN's fixtures, on every version you claim](#tests-ckans-fixtures-on-every-version-you-claim)
- [CI and release](#ci-and-release)
- [Version facts](#version-facts)

## Every change is an action, with an auth function of the same name

Anything that changes state is an action function, registered through `IActions` with a name that starts with the
extension's name (`<extension>_<object>_<verb>`). For every action there is an auth function with the same name,
registered through `IAuthFunctions`, and the action starts with `toolkit.check_access("<its own name>", context,
data_dict)`.

Why: the API, the CLI, other extensions and your own pages then follow the same rules. A site can change one
permission with `toolkit.chained_auth_function` without touching the others. Shared logic goes into the auth function,
which can delegate to another one; the action does not check someone else's name.

How CKAN does it:

- Core checks the action's own name: `package_show` calls
  [`_check_access('package_show', ...)`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/action/get.py#L1016),
  and the auth function has the same name
  ([auth/get.py](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/auth/get.py#L106)).
- Delegation happens in the auth layer: the auth function `package_patch`
  [calls `authz.is_authorized('package_update', ...)`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/auth/patch.py#L7-L8).
- Two plugins that register the same action name
  [raise `NameConflict`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/__init__.py#L525-L535), so the
  prefix matters.
- ckanext-xloader registers
  [`xloader_submit` and `xloader_status` as actions](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/plugin.py#L238-L243)
  and [as auth functions](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/plugin.py#L247-L251),
  and the action [checks its own name](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/action.py#L45).
  ckanext-pages does the same for
  [almost all of its actions](https://github.com/ckan/ckanext-pages/blob/28eba99ad85d3b9037f5aaddad1f083300c69041/ckanext/pages/plugin.py#L93-L107)
  (`ckanext_pages_revision_restore` checks `ckanext_pages_update` instead).

Two related rules:

- Do not write "is the user logged in" inside the action. `authz.is_authorized` lets sysadmins through and
  [refuses anonymous users](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/authz.py#L231-L243) for every auth
  function that is not decorated with `toolkit.auth_allow_anonymous_access`. A sysadmin-only auth function just
  returns `{"success": False}`, as core's
  [`config_option_update`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/auth/update.py#L282-L287) does.
- Mark read-only actions with
  [`toolkit.side_effect_free`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/__init__.py#L705-L710), so
  the API accepts GET. Everything else needs POST. Keep fetches of outside addresses and other side effects out of
  GET actions.

## Views read the form, call the action and show the errors

A view does not write to the database. It builds `data_dict` from the form, calls the action with the current user,
and maps the exceptions: `NotAuthorized` to 403, `ObjectNotFound` to 404, `ValidationError` to the same form again
with `errors` and `error_summary`. On success it redirects.

Why: the view then needs no rules of its own, and `ValidationError`'s `{field: [messages]}` shape fills the form.

How CKAN does it:

- Core's admin config page
  [calls `config_option_update` and re-renders on `ValidationError`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/views/admin.py#L87-L111).
- ckanext-scheming
  [calls `package_patch` and maps all three exceptions](https://github.com/ckan/ckanext-scheming/blob/de22cc4ecf091ef50cd473be2b6baa767c7ff2d4/ckanext/scheming/views.py#L100-L119).
- ckanext-xloader validates `data_dict` with
  [a navl schema that `context["schema"]` can override](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/action.py#L47-L50).

## Use `ckan.plugins.toolkit`, and list any exception with a reason

Import from `ckan.plugins` and `ckan.plugins.toolkit`. Anything else under `ckan.*` can change between releases
without notice.

Why: the toolkit is what CKAN keeps stable for extensions. The rest is internal.

Some things are not in the toolkit at all, in any of 2.10, 2.11 and 2.12: the Redis connection
(`ckan.lib.redis.connect_to_redis`), the pagination class `Page`, and the job worker. Others arrive late:
`toolkit.get_job_queue` and `toolkit.job_from_id` only
[exist from 2.12](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/plugins/toolkit.py#L42-L46); 2.11 exports
[only `enqueue_job`](https://github.com/ckan/ckan/blob/ckan-2.11.7/ckan/plugins/toolkit.py#L42). Well-kept extensions
also import internals where there is no public way; ckanext-xloader's auth module
[imports `ckan.authz`](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/auth.py#L1). So the rule is
not "never", but "only with a reason you can name".

### Import check

We run a small script in CI that parses the extension's Python files (with `ast`) and fails on any import from
`ckan.*` outside `ckan.plugins` that is not listed, with a reason, in a file `ckan-imports-allowed.txt` in the
extension's root. It also fails on a listed import that is no longer used, so the list stays true. Tests and
migrations are not checked.

The script is in our extensions' repositories as `bin/check-ckan-imports`, for example
[ckanext-ai-connector/bin/check-ckan-imports](https://github.com/bjornhagstrom/ckanext-ai-connector/blob/v0.4.1/bin/check-ckan-imports).
Run it from the extension's root with `python3 bin/check-ckan-imports`.

## Interfaces between extensions

If your extension offers an interface to other extensions, subclass `Interface` and give every method a body that
returns a harmless default (the input unchanged, `True`, `[]`). Implementers should use
`plugins.implements(IFoo, inherit=True)` to get those defaults. As the caller, do not assume a method exists: guard
it with `getattr`, `hasattr` or `except AttributeError`.

Why: without `inherit=True` a plugin only records that it implements the interface. It does not get the default
methods ([`implements`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/plugins/base.py#L181-L201)). An implementer
that writes `implements(IFoo)` and defines one method is natural, and it should not break the caller.

How well-kept extensions do it:

- ckanext-dcat's
  [`IDCATURIGenerator`](https://github.com/ckan/ckanext-dcat/blob/v2.4.6/ckanext/dcat/interfaces.py#L4-L21) returns
  the default URI from each method.
- ckanext-harvest
  [catches `AttributeError`](https://github.com/ckan/ckanext-harvest/blob/f40fdbc4f21003d9884dc2b18aa74e93e1b35678/ckanext/harvest/logic/validators.py#L117-L121)
  when it calls a harvester, and ckanext-pages
  [checks `hasattr`](https://github.com/ckan/ckanext-pages/blob/28eba99ad85d3b9037f5aaddad1f083300c69041/ckanext/pages/logic/schema.py#L49-L51)
  before it calls an optional hook.
- To use another extension's interface only when that extension is installed, ckanext-xloader
  [imports it in `try/except ImportError`](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/plugin.py#L16-L20)
  and [implements it only if the import worked](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/plugin.py#L46-L47).

## Reach another extension through its actions

To use another extension, call its public action with `toolkit.get_action("name")`. `get_action` raises `KeyError`
when the action is not registered, which means the extension is not loaded. Do not import its model or logic modules.

Why: an action keeps working when the other extension refactors, and it runs that extension's auth check. A direct
call into its model does neither.

How well-kept extensions do it:

- ckanext-dcat
  [calls `scheming_dataset_schema_show` and treats `KeyError` as "not loaded"](https://github.com/ckan/ckanext-dcat/blob/v2.4.6/ckanext/dcat/plugins/__init__.py#L52-L62).
- ckanext-xloader
  [detects ckanext-validation by its action](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/utils.py#L72-L79),
  not by its plugin name, so it still works when a site renames the plugin.

The exception is an extension point that the other extension documents, such as subclassing a DCAT profile.

## Declare every config option, with a type and a default

Declare every option your extension reads in `ckanext/<extension>/config_declaration.yaml`, with `key`, `default`,
`description` and, when the value is not a string, `type`. Load the file with the
[`toolkit.blanket.config_declarations`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/plugins/blanket.py#L73-L75)
decorator on the plugin class.

Why: `config.get(key)` then returns a typed value with the declared default, `ckan config describe` shows the option,
and the default lives in one place instead of in the description and the code. From 2.11, reading an undeclared key
without a default
[logs "Option ... is not declared"](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/common.py#L137-L140); in 2.10
it did so [only in strict mode](https://github.com/ckan/ckan/blob/ckan-2.10.11/ckan/common.py#L139-L143).

How well-kept extensions do it: ckanext-xloader
[decorates its plugin](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/plugin.py#L33) and declares
options [with a type and a default](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/config_declaration.yaml#L65-L73);
ckanext-pages
[uses the decorator too](https://github.com/ckan/ckanext-pages/blob/28eba99ad85d3b9037f5aaddad1f083300c69041/ckanext/pages/plugin.py#L115).

Mind the versions: the type `float` and the flags `nullable` and `flask` only exist from 2.12 (see
[Version facts](#version-facts)).

## Settings a sysadmin edits at runtime

For a value a sysadmin changes on a page, add the option to the schema in `IConfigurer.update_config_schema` and save
it with the core action `config_option_update`. Reading it is a plain `config.get`. If that does not fit (for example,
a secret that must not appear in `config_option_show`), keep your own rows behind your own actions. Do not read or
write CKAN's private config cache (`ckan.lib.app_globals._CONFIG_CACHE`).

Why: `config_option_update` validates the value, stores it, and
[marks the config as changed](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/action/update.py#L1360) so
other workers reload it. Its auth function is
[sysadmin-only](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/auth/update.py#L282-L287).
`_CONFIG_CACHE` is [an underscore name](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/lib/app_globals.py#L66-L67)
with no promise behind it.

How CKAN does it: the
[`update_config_schema` docstring](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/plugins/interfaces.py#L796-L820)
and core's [example plugin](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckanext/example_iconfigurer/plugin.py#L33-L50).
None of the extensions we read uses this mechanism, so core is the only model here.

## Nested action calls get a fresh context

When an action calls another action, pass `toolkit.fresh_context(context)`, not the caller's context. To change a
key, copy the result: `dict(toolkit.fresh_context(context), ignore_auth=True)`. The form
`fresh_context(context, **overrides)` only exists from 2.10.11 and 2.11.6, and raises `TypeError` on earlier releases.

Why: the context carries keys such as `schema`, `package` and `use_cache`. `package_show`, for example,
[uses `context["schema"]` if it is set](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/action/get.py#L1066),
so an update schema from the outer call would leak into it.
[`fresh_context`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/__init__.py#L912-L927) copies only a few
keys: in 2.12 the session, the user, `ignore_auth`, `defer_commit` and the cache key; in 2.10 and 2.11 also `model`, and
no cache key. It is in the toolkit from 2.10.

How CKAN does it: core
[calls `package_show` with `fresh_context(parent_context, ignore_auth=True, ...)`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/__init__.py#L945-L947).

## Background jobs: `toolkit.enqueue_job`, and store the result yourself

Start long work with `toolkit.enqueue_job(fn, args, kwargs, title=..., queue=..., rq_kwargs=...)`. Your own queue name
is normal; the site runs `ckan jobs worker default <your-queue>`. Write the job's outcome to the database yourself
(your own table, or `task_status`), keyed by the job id, and read it from there. Do not read the result back from rq.

Why: CKAN pins a different rq version in each release, across two major versions, (see [Version facts](#version-facts)), and the result API
changed between them. CKAN itself never reads a job result: `job_show` and `job_list` return
[only id, title, created and queue](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/lib/jobs.py#L186-L207). A job
on CKAN's queue also runs in CKAN's worker, which sets up the environment and the database session for you.

How CKAN does it:

- The worker command
  [documents custom queues](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/cli/jobs.py#L25-L39).
- Core's datapusher
  [writes its status to `task_status` with a local session](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckanext/datapusher/logic/action.py#L125-L132),
  and so does ckanext-xloader
  ([action.py](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/action.py#L136-L139)).
- ckanext-xloader
  [enqueues with a title, a queue and a timeout from its config](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/action.py#L166-L176).

## Redis keys include the site id

If your extension keeps its own keys in Redis (counters, rate limits, locks), put the site id in them, for example
`ckan:<ckan.site_id>:<extension>:...`.

Why: CKAN supports several sites on one Redis database. Without the site id, two sites share your counters and limits.

How CKAN does it: CKAN prefixes its job queues
["to avoid key collisions when the same Redis database is used for multiple CKAN instances"](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/lib/jobs.py#L10-L16),
[with `ckan:<site_id>:`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/lib/jobs.py#L45-L50). ckanext-harvest
[puts the site id in its queue names and keys](https://github.com/ckan/ckanext-harvest/blob/f40fdbc4f21003d9884dc2b18aa74e93e1b35678/ckanext/harvest/queue.py#L99-L116).

## Prefix template helpers; load JavaScript through webassets

Give every template helper the extension's prefix. Load JavaScript and CSS through webassets (`toolkit.add_resource`,
`webassets.yml`, `{% asset %}`), and write behaviour as a `ckan.module` bound with `data-module`, not as inline
`<script>` blocks.

Why: two plugins that register the same action name get an error, but two plugins that register the same helper name
do not: [one silently replaces the other](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/lib/helpers.py#L2807-L2812),
and which one wins
[has changed between releases](https://github.com/ckan/ckan/blob/ckan-2.12.1/CHANGELOG.rst?plain=1#L630-L633). Bundled assets
are cached and minified; inline scripts are not.

How well-kept extensions do it:

- ckanext-dcat's helpers are
  [`dcat_get_endpoint` and `dcat_endpoints_enabled`](https://github.com/ckan/ckanext-dcat/blob/v2.4.6/ckanext/dcat/plugins/__init__.py#L115-L119).
- ckanext-scheming
  [registers its assets](https://github.com/ckan/ckanext-scheming/blob/de22cc4ecf091ef50cd473be2b6baa767c7ff2d4/ckanext/scheming/plugins.py#L102)
  and [declares a bundle that preloads `base/main`](https://github.com/ckan/ckanext-scheming/blob/de22cc4ecf091ef50cd473be2b6baa767c7ff2d4/ckanext/scheming/assets/webassets.yml#L6-L13).
- ckanext-spatial
  [defines its behaviour as a `ckan.module`](https://github.com/ckan/ckanext-spatial/blob/119376fff77bf0122d576482b5430e79c836ebcd/ckanext/spatial/assets/js/spatial_query.js#L3).

## CSRF on your own forms

Every POST form includes `{{ h.csrf_input() }}`, and JavaScript sends the token in the `X-CSRFToken` header, as
[core's client does](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/public/base/javascript/client.js#L54-L58)
with the token from the
[`<meta>` tags in `base.html`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/templates/base.html#L26-L27).

That is not enough on 2.10 and 2.11. There, the default `ckan.csrf_protection.ignore_extensions: true`
([2.10](https://github.com/ckan/ckan/blob/ckan-2.10.11/ckan/config/config_declaration.yaml#L718-L724),
[2.11](https://github.com/ckan/ckan/blob/ckan-2.11.7/ckan/config/config_declaration.yaml#L713-L719)) means CKAN
[does not check CSRF tokens on extension blueprints](https://github.com/ckan/ckan/blob/ckan-2.10.11/ckan/config/middleware/flask_app.py#L351-L353)
([2.11](https://github.com/ckan/ckan/blob/ckan-2.11.7/ckan/config/middleware/flask_app.py#L337-L339)). In 2.12 the
option is [removed and the token is always checked](https://github.com/ckan/ckan/blob/ckan-2.12.1/CHANGELOG.rst?plain=1#L502-L505).

If your extension supports 2.10 or 2.11, do one of these:

- Tell sites to set `ckan.csrf_protection.ignore_extensions = false`. This protects every extension, but it depends
  on each site doing it.
- Check the token in your own blueprint. CKAN keeps its CSRF object in
  [`app.extensions["csrf"]`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/config/middleware/flask_app.py#L87)
  in all three versions. Skip the requests CKAN itself skips, those not signed in with a session cookie (API-token
  and anonymous requests), as [CKAN does](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/config/middleware/flask_app.py#L496-L505):

  ```python
  @blueprint.before_request
  def _check_csrf():
      from flask import current_app, g, request

      if request.method in ("GET", "HEAD", "OPTIONS") or g.get("login_via_auth_header"):
          return None
      csrf = current_app.extensions.get("csrf")
      if csrf is None or not current_app.config.get("WTF_CSRF_ENABLED", True):
          return None
      csrf.protect()  # a missing or wrong token gives a 400
      return None
  ```

  On 2.12 this repeats core's check, which does no harm.

Test it with a real token sent as a form field, in a request signed in with a session cookie, and once without the
token. A request signed in with an `Authorization` header, or an anonymous one, is exempt, so it proves nothing. Also note that core's own
test config turns CSRF off from 2.11.7 and in 2.12
([`WTF_CSRF_ENABLED = false`](https://github.com/ckan/ckan/blob/ckan-2.12.1/test-core.ini#L82)), so a CSRF test must
turn it back on. A module-level `pytest.mark.ckan_config("WTF_CSRF_ENABLED", "true")` does that on 2.10, 2.11
and 2.12; to test a site that turned it off, `monkeypatch.setitem(app.flask_app.config, "WTF_CSRF_ENABLED", False)`.

## Lists of what a user may edit follow `package_update`, and never show more than they may read

A page that lists "the datasets you can fix" (a work list, a bulk editor, a migration) must use the same rule as the
save it leads to, or its numbers and rows disagree with what the user can actually do. CKAN's rule is
[`package_update`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/auth/update.py#L15-L58), the same in 2.10, 2.11 and 2.12:

- a dataset in an organisation: `update_dataset` there;
- a dataset without an organisation: [`create_unowned_dataset` and `create_dataset_if_not_in_organization`, or
  `create_dataset` in any organisation](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/auth/update.py#L34-L38);
- otherwise, with `ckan.auth.allow_dataset_collaborators` on, a
  [collaborator with capacity editor or admin](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/auth/update.py#L42-L48).

Being allowed to edit must never widen what is shown. Who may *read* a dataset is decided separately, by permission
labels ([`DefaultPermissionLabels`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/lib/plugins.py#L594-L637)). A private dataset without an
organisation carries only `creator-<id>`, so only its creator and sysadmins may read it, even where others may edit
unowned datasets. Such datasets exist: on 2.10 and 2.11, deleting an organisation
[sets `owner_org` to NULL with plain SQL](https://github.com/ckan/ckan/blob/ckan-2.10.11/ckan/logic/action/delete.py#L404-L418) and leaves
`private` as it was. CKAN also refuses to save them
([`datasets_with_no_organization_cannot_be_private`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/logic/validators.py#L895-L923)), so a list
that offers them can never be cleared. Because that SQL does not reindex, `package_show` keeps returning the old
organisation from the search index, and a save of such a dataset fails until `ckan search-index rebuild`.

If the list is built with SQL for speed, add the readability condition to every branch of the query (or check
`package_show` per row), and test the cases: an editor of another organisation, a member, a collaborator as editor
and as member, the creator of a private dataset whose organisation was deleted, and each config combination. Every
write still goes through `package_patch` or `package_update` as the user, so CKAN's own check is the last word.

## Tests: CKAN's fixtures, on every version you claim

- Use CKAN's pytest plugin (`--ckan-ini=test.ini`), its fixtures (`with_plugins`, `clean_db`, `clean_index`, `app`,
  the `ckan_config` mark) and `ckan.tests.factories`. Do not reach into private CKAN state in `conftest.py`.
- If the extension has its own tables, override `clean_db` so every test gets them, as ckanext-pages does
  ([conftest.py](https://github.com/ckan/ckanext-pages/blob/28eba99ad85d3b9037f5aaddad1f083300c69041/ckanext/pages/tests/conftest.py#L4-L7)),
  with core's [`migrate_db_for`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/tests/pytest_ckan/fixtures.py#L390-L409).
  A fixture with another name leaves tests that only ask for `clean_db` without the tables, depending on test order.
- `helpers.call_action`
  [skips authorization](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/tests/helpers.py#L103-L105): it
  [sets `ignore_auth` to `True`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/tests/helpers.py#L130). A test
  that expects `NotAuthorized` must pass `ignore_auth: False` in the context, or use `helpers.call_auth`.
- Run the tests in CI on every CKAN version you say you support. The versions differ in ways that tests catch and
  reading does not: plugin order, migrations, CSRF and the rq API (see [Version facts](#version-facts)).
  ckanext-dcat runs
  [2.10, 2.11 and 2.12 with `fail-fast: false`](https://github.com/ckan/ckanext-dcat/blob/v2.4.6/.github/workflows/test.yml#L28-L39).
- When code must differ by CKAN version, branch with `toolkit.check_ckan_version(min_version=...)`, as
  [ckanext-xloader does](https://github.com/ckan/ckanext-xloader/blob/2.8.0/ckanext/xloader/utils.py#L244-L250). For
  differences in a library (rq, urllib3), test for the feature instead.

## CI and release

- **Lint first.** A fast job that fails on syntax errors and undefined names before the slow tests run.
  ckanext-dcat runs
  [`flake8 --select=E901,E999,F821,F822,F823`](https://github.com/ckan/ckanext-dcat/blob/v2.4.6/.github/workflows/test.yml#L22-L23).
- **Tests before publish.** The release workflow runs the tests and does not publish if they fail. ckanext-xloader
  [checks that the tag matches the version, then calls its test workflow](https://github.com/ckan/ckanext-xloader/blob/2.8.0/.github/workflows/publish.yml#L44-L58).
- **Least privilege, pinned actions.** Set
  [`permissions: {}`](https://github.com/ckan/ckanext-dcat/blob/v2.4.6/.github/workflows/publish-pypi.yml#L9) at the top
  and grant per job; check out with `persist-credentials: false`; pin every action to a commit SHA. That includes the
  PyPI publish step, which runs in the job that holds `id-token: write`
  ([ckanext-dcat](https://github.com/ckan/ckanext-dcat/blob/v2.4.6/.github/workflows/publish-pypi.yml#L54)).
- **`pyproject.toml`** for the package metadata, as
  [ckanext-dcat](https://github.com/ckan/ckanext-dcat/blob/v2.4.6/pyproject.toml#L1-L3) and most well-kept extensions
  now do. `setup.py` can stay for Babel's `message_extractors` only.
- **`ckanext/__init__.py` as a namespace package**, with the same
  [`declare_namespace` / `extend_path` fallback as core](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckanext/__init__.py#L3-L9).
- **CKAN's Babel extractor** for templates: `ckan.lib.extract:extract_ckan`, configured in `message_extractors`
  ([ckanext-dcat](https://github.com/ckan/ckanext-dcat/blob/v2.4.6/setup.py#L4-L10)) and registered as a
  `babel.extractors` entry point
  ([ckanext-xloader](https://github.com/ckan/ckanext-xloader/blob/2.8.0/pyproject.toml#L77-L78)). It loads CKAN's
  Jinja extensions and
  [sets `trimmed` and `silent=False`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/lib/extract.py#L8-L24).
  CKAN [trims `{% trans %}` blocks at runtime](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/config/middleware/flask_app.py#L256),
  so a plain Jinja extractor that does not trim extracts a multi-line block with a different msgid, and the string
  is never translated. A template that fails to parse raises an error instead of being skipped in silence.

## Version facts

Things that differ between CKAN 2.10, 2.11 and 2.12 and that an extension supporting all three must handle.
Checked against 2.10.11, 2.11.7 and 2.12.1, and earlier patch releases where named.

- `toolkit.validate_action_data` exists
  [from 2.11](https://github.com/ckan/ckan/blob/ckan-2.11.7/ckan/plugins/toolkit.py#L147-L152). It is not in 2.10.
- `toolkit.get_job_queue` and `toolkit.job_from_id` exist
  [from 2.12](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/plugins/toolkit.py#L42-L46).
- On 2.10, `ckan db upgrade`
  [runs only core migrations](https://github.com/ckan/ckan/blob/ckan-2.10.11/ckan/cli/db.py#L60-L66); each plugin
  needs `ckan db upgrade -p <plugin>`. From 2.11, `ckan db upgrade`
  [also applies pending plugin migrations](https://github.com/ckan/ckan/blob/ckan-2.11.7/ckan/cli/db.py#L75-L91)
  unless `--skip-plugins` is given. Your install docs must say which.
- From 2.11, `IConfigDeclaration`, `IConfigurer`, `ITranslation` and `IValidators`
  [are iterated in reverse plugin order](https://github.com/ckan/ckan/blob/ckan-2.12.1/CHANGELOG.rst?plain=1#L1333-L1339)
  ([core.py](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/plugins/core.py#L109-L110)), so a plugin earlier in
  `ckan.plugins` wins, as with templates.
- From 2.11, reading an undeclared option without a default
  [logs a warning](https://github.com/ckan/ckan/blob/ckan-2.11.7/ckan/common.py#L137-L140).
- The config option type `float`
  [exists only from 2.12](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/config/declaration/load.py#L42-L49)
  ([2.11 has no `float`](https://github.com/ckan/ckan/blob/ckan-2.11.7/ckan/config/declaration/load.py#L40-L46)), and
  so do the flags [`flask` and `nullable`](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/config/declaration/option.py#L138-L141).
- CSRF: on 2.10 and 2.11 extension blueprints are not checked by default; on 2.12 they always are (see
  [CSRF on your own forms](#csrf-on-your-own-forms)).
- In 2.10 before 2.10.10 and in 2.11.0 to 2.11.4, a request not signed in with a session cookie (an API token, or
  simply an anonymous request) [exempted the whole view from CSRF checks](https://github.com/ckan/ckan/blob/ckan-2.11.4/ckan/config/middleware/flask_app.py#L400-L407)
  for the rest of the process, not just that request. From 2.10.10 and 2.11.5 only
  [that request is exempt](https://github.com/ckan/ckan/blob/ckan-2.11.7/ckan/config/middleware/flask_app.py#L473-L480).
  If your extension relies on CKAN's check, require at least those versions.
- Core's `test-core.ini` sets
  [`WTF_CSRF_ENABLED = false`](https://github.com/ckan/ckan/blob/ckan-2.12.1/test-core.ini#L82) from 2.11.7 and in
  2.12, but not in 2.10.
- Bootstrap is [5.1.3 in 2.10](https://github.com/ckan/ckan/blob/ckan-2.10.11/ckan/public/base/vendor/bootstrap/js/bootstrap.js#L2) and
  [2.11](https://github.com/ckan/ckan/blob/ckan-2.11.7/ckan/public/base/vendor/bootstrap/js/bootstrap.js#L2), and
  [5.3.8 in 2.12](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/public/base/vendor/bootstrap/js/bootstrap.js#L2). Classes added in Bootstrap
  5.2, such as `text-bg-*`, are missing from 2.10 and 2.11's CSS: a badge with `text-bg-warning` shows white text
  on no background there. Use `bg-*` with a text colour class.
- Select2 is [3.5.4 in 2.10](https://github.com/ckan/ckan/blob/ckan-2.10.11/ckan/public/base/vendor/select2/select2.js#L4) and 2.11, and
  [4.1.0 in 2.12](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/public/base/vendor/select2/select2.full.js#L2). Select2 3.5
  [copies the `<select>`'s classes to its own box](https://github.com/ckan/ckan/blob/ckan-2.10.11/ckan/public/base/vendor/select2/select2.js#L320-L351),
  so a `form-control` on a `data-module="autocomplete"` select draws a second frame and arrow. CKAN's own searchable
  selects [have no class](https://github.com/ckan/ckan/blob/ckan-2.12.1/ckan/templates/package/snippets/package_basic_fields.html#L34).
- CKAN pins rq
  [1.11.0 in 2.10](https://github.com/ckan/ckan/blob/ckan-2.10.11/requirements.txt#L124),
  [1.16.2 in 2.11](https://github.com/ckan/ckan/blob/ckan-2.11.7/requirements.txt#L125) and
  [2.10.0 in 2.12](https://github.com/ckan/ckan/blob/ckan-2.12.1/requirements.txt#L128). Code that uses rq directly
  runs against two different major APIs (rq 1 and rq 2).

## Thanks

To Blagoja Bozinovski, whose review of
[ckanext-ai-connector](https://github.com/bjornhagstrom/ckanext-ai-connector/issues?q=is%3Aissue+author%3Ablagojabozinovski)
made us go back to CKAN's source, and so started this list.

## License

[CC BY 4.0](LICENSE).

AI assistance: prepared with Claude (Anthropic) under my direction and review.
