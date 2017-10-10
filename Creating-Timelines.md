The [full Documentation](https://demo.mageewp.com/magee-shortcodes-demo/timeline-shortcode/) includes example usage (click on the **Get the code**)

## From Scratch

- Open the page you want to add a timeline to and click on the **Magee Shortcodes Pro** button to launch the interface to start the shortcode wizard.
- Select **Timeline**
- Set the number of **Columns** (items)
- Scroll to **Title** and give the first element a heading (e.g. Letter of Interest)
- Give the element a **Time** (e.g 01/2018)
- Give a (short) bit of expletive text in **Text**

This will create a timeline shortcode with the following:

```
[ms_timeline columns="4"  class="" id=""]
[ms_timeline_item title="Title" time="2017"]Your Content Goes Here[/ms_timeline_item]
[/ms_timeline]
```

To add **items**, copy the `[ms_timeline_item]...[/ms_timeline_item]` and edit. A full example of a 4 column timeline will look like this:

```
[ms_timeline columns="4"  class="" id=""]
[ms_timeline_item title="Title" time="2017"]Your Content for 2017 Goes Here[/ms_timeline_item]
[ms_timeline_item title="Title Two" time="2018"]Your Content for 2018 Goes Here[/ms_timeline_item]
[ms_timeline_item title="Title Three" time="2019"]Your Content for 2019 Goes Here[/ms_timeline_item]
[ms_timeline_item title="Title Four" time="2020"]Your Content for 2020 Goes Here[/ms_timeline_item]
[/ms_timeline]
```

## Existing Timeline

Just update the attributes on the shortcode for what you need.

```
[ms_timeline columns="4"  class="" id=""]
[ms_timeline_item title="Title" time="2017"]This is a better thing[/ms_timeline_item]
[ms_timeline_item title="Title Two" time="2018"]Your Content for 2018 Goes Here[/ms_timeline_item]
[ms_timeline_item title="Title Three" time="2019"]Your Content for 2019 Goes Here[/ms_timeline_item]
[ms_timeline_item title="Title Four" time="2020"]Your Content for 2020 Goes Here[/ms_timeline_item]
[/ms_timeline]
```