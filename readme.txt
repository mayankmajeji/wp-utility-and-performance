=== WP Utility and Performance ===
Contributors: mayankmajeji, ThemeMantis
Tags: performance, optimize, security, utility, pagespeed
Requires at least: 4.6
Tested up to: 7.2
Requires PHP: 5.2
Stable tag: 1.1.4
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Switch off the files and tags WordPress loads that your site doesn't use, and control auto-updates, RSS feeds and widget shortcodes.

== Description ==

WordPress, themes and plugins load things on every page that many sites never use: the emoji script, the Dashicons icon font, oEmbed files, extra tags in the page head. Each one is a little more for the browser to download.

WP Utility and Performance gives you one settings screen with a switch for each, so you can turn off what your site doesn't need. It adds no CSS or JavaScript of its own to the front of your site.

= What you can switch on or off =

* The emoji script and WordPress embeds on the front of your site
* Dashicons for everyone except administrators
* Version numbers on CSS and JavaScript file links
* The WordPress version number in your page source
* XML-RPC, and the RSD link, WLW manifest and shortlink tags in the page head
* RSS feeds and the feed links in the page head
* Featured images in RSS feeds
* Auto-updates for themes and plugins
* Shortcodes in widgets

= Credits =

Built and maintained by <a href="https://mayankmajeji.com/" rel="friend" title="Mayank Majeji">Mayank Majeji</a>, co-founder of <a href="https://pluginauditor.com/" rel="friend">Plugin Auditor</a> and <a href="https://unmaskwp.com/" rel="friend">UnmaskWP</a>.

= More free plugins by the author =

* <a href="https://wordpress.org/plugins/ultimate-auditor/">Ultimate Auditor</a>: check the plugins on your site for security and quality issues, from your WordPress admin.
* <a href="https://wordpress.org/plugins/smart-captcha-alternative-with-cloudflare-turnstile/">Smart CAPTCHA Alternative with Cloudflare Turnstile</a>: stop form spam with Cloudflare Turnstile.
* <a href="https://wordpress.org/plugins/menupilot/">MenuPilot</a>: import and export menus, with a preview first.

If this plugin helps you, a rating on WordPress.org helps others find it.

== Installation ==

1. Install WP Utility and Performance plugin by uploading the `wp-utility-and-performance` directory to the `/wp-content/plugins/` directory.
2. Activate WP Utility & Performance through the `Plugins` menu in WordPress.
3. Enable/Disable Options from `Settings > WP Utility & Performance` menu.

== Screenshots ==

1. Settings Page in Admin Dashboard

== Frequently Asked Questions ==

= How does it make my site faster? =

By not loading files your site doesn't use. For example, WordPress loads its emoji script on every page by default. If you don't need it, switch it off and that request goes away.

= Does it add any CSS or JavaScript to my site? =

No. It only removes things. Nothing is added to the front of your site.

= Can switching something off break my site? =

Each option turns off one specific feature, and nothing is off until you switch it off. If your theme or a plugin relies on something (for example Dashicons on the front end), leave that option on. If something looks wrong after a change, switch the option back.

= Is it safe to use? =

The code follows the WordPress coding standards and adds nothing to the front of your site. If you find a problem, please post in the plugin's support forum on WordPress.org.

== Changelog ==

= 1.0 =
* Initial version

= 1.0.1 =
* Bugs Fixed
* Readme File Spelling Corrected

= 1.1 =
* Escaped output to enhance security

= 1.1.1 =
* Tested upto WordPress 6.5
* Removed extra tags

= 1.1.2 =
* Updated stable tag

= 1.1.3 =
* Updated Sidebar content
* Updated Styles

= 1.1.4 =
* Fixed: "Remove Shortlink" now removes the shortlink tag and header. Before, the setting had no effect.
* Fixed: PHP deprecation notices on the settings page with PHP 8.2 and higher.
* Requires WordPress 4.6 or higher.
* Tested up to WordPress 7.2.
