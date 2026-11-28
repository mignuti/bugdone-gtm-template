# bugd.one – Google Tag Manager template

A custom tag template for [Google Tag Manager](https://tagmanager.google.com) (web containers) that adds
[bugd.one](https://bugd.one) to any website running GTM – no plugin and no code changes:

- **Report button** for visitors: bug reports with text and a one-tap screenshot (password and payment
  fields are blacked out automatically); with support or feedback enabled in the project also photos and
  voice messages.
- **JavaScript error tracking** (optional): uncaught errors in the browser appear as crashes in your
  bugd.one dashboard, including the last steps before them.

bugd.one is hosted in the EU. The template sets no cookies and reads neither the dataLayer nor page content.

## Setup

1. Get your **project key** (`bk_live_…`) in bugd.one under **Project → Settings**. It is public by design.
   Never enter the server key (`bk_server_…`) in Tag Manager.
2. Add the template from the Community Template Gallery (or import `template.tpl` under
   **Templates → Tag Templates → New → ⋮ → Import**).
3. Create a tag from it, enter the project key, choose **Show the report button** and/or
   **Capture JavaScript errors** and use the trigger **Initialization – All Pages**.
4. Test with **Preview**, then publish the container.

All fields are explained in the [documentation](https://bugd.one/docs#gtm).

## Permissions

| Permission | Scope |
|---|---|
| Inject scripts | `https://bugd.one/*` only |
| Access global variables | execute `Bugdone.initBugdone` and `BugdoneCrashReporter.initCrashReporter` only |
| Logs to console | debug/preview only |

## Privacy

As the website operator you are the controller for the data sent through the template; bugd.one
(Mignuti Media, Germany) processes it on your behalf. Mention bugd.one in your privacy policy and conclude
the [data processing agreement](https://bugd.one/datenschutz/avv). Details:
[bugd.one/datenschutz](https://bugd.one/datenschutz).

## Support

Questions and problems: open an issue in this repository or use the report button on [bugd.one](https://bugd.one).

## License

[Apache License 2.0](LICENSE)
