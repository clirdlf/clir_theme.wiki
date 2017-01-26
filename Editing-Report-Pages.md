# Basic Workflow

- Get a report from the spreadsheet to work on (e.g. pub120) and locate what is currently on the website ([https://www.clir.org/pubs/abstract/reports/pub120](https://www.clir.org/pubs/abstract/reports/pub120))
- Search the WordPress instance in the **Pages** for the **Abstract**.
- Rename the **Abstract** the name of the publication (e.g. _Use and Users of Electronic Library Resources: An Overview and Analysis of Recent Research Studies_). 
- Rename the slug (e.g. `pub120`)
- Set the proper Parent page (Abstract under **CLIR Reports**, additional pages under this renamed page)
- Set the date
- Remove any extraneous/incorrect HTML code (copy contents from **Text** tab in to Atom for processing)
- Add PDF with the thumbnail to the main landing page.
- Fix links on the **Contents** page.
- Make sure links go where they're supposed to.
- Make sure entire page is there
- **Remove** links back to "List all Reports"
- Update Google Sheet

## For each child page:
* give it the right parent
* change permalink(without name of parent page!)
* change date
* If entire page isn’t there, copy and paste from old site to page in visual editor
* delete greater than links at both top and bottom
* remove target=blank
* fix footnotes
* content page: fix anchor links to different sections on the page
* remove any style= if it's there


## Checklist

- [ ] Set the date for the report (Month and Year)
- [ ] Rename Abstract to report name
- [ ] Set correct parent page
- [ ] Fix slug (same as on clir.org, sans `.html`
- [ ] Remove `target="_blank"` from page source
- [ ] Fix footer links
- [ ] Ensure page anchors work (e.g. table of contents, footnotes)
- [ ] Verify links work correctly (update wordpress `id` attribute)
- [ ] Add PDF link with image to the right on abstract page
- [ ] Fix broken images
- [ ] Ensure all page content was migrated
- [ ] Update Google Sheet with redirects
- [ ] Update Google Sheet that the item has been migrated

## PDFs

To get new PDFs and their thumbnails, most of the time you can just upload the new PDF and a new thumbnail will be generated. However, in some instances the title page wasn't included with the PDF 😦 In these cases you'll need to upload the PDF and in the Media Library, reset the "Feature Image."

- In the Media, select the PDF and then **Edit more details** on the right.
- Click **Remove featured image**
- Click **Set featured image**
- Upload the cover image
- Click **Set featured image
- Click **Update**

Now you can add the media file to the page with the "Add Media" button.

## Atom

- `shift + command + f` - Find all
- ` style="[^\"]*"` - Regex find all style and remove
- ` target="_blank"` - Remove all target blank