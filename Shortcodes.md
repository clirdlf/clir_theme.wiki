WordPress comes with a lot of already built-in short codes that allow you to easily add functionality to web pages. Check out the WordPress Codex for the [built-in shortcodes](https://codex.wordpress.org/Shortcode).

You also have access to the [MageeWP Pro](https://www.mageewp.com/magee-shortcode-guide.html#usage) shortcodes.

If that weren't enough of these, CLIR/DLF has additional shortcodes for our specific needs.

* \[community_calendar\]
* \[email\]
* \[recent_publications\]


## Community Calendar

Creates an unordered list of upcoming events from the DLF Community Calendar. All attributes are optional with the following defaults.

```
[community_calendar width="800" height="600" bgcolor="#FFFFFF" color="#2F6309" ctz="America/New_York" frameborder="0" scrolling="no" style="border-width:0;"][/community_calendar]
```

## Email

To make it easier to add email addresses without SpamBots filling your inbox, you can use the `[email]` shortcode.

For example, in the text of your page/post, you can add 

```
[email]ljohn.doe@mysite.com[/email]
```

On the page, this will be rewritten as

```
&#106;&#111;h&#110;&#46;&#100;&#111;&#101;&#64;mysit&#101;.&#99;&#111;&#109;
```

But will appear on the page (and function) as an email link.

## Recent Publications

This shortcode generates code to display recent reports. By default it will display all reports.

```
[recent_publications count="" sort_order="desc" sort_column="post_date"][/recent_publications]
```