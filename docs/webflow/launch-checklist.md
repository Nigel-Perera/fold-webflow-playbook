# Webflow launch checklist

Use on staging before handoff or an authorized release. Record the URL, date, widths and browsers tested, results, and outstanding issues in the project note. Mark checks that do not apply.

## Layout and content

- [ ] Compare representative pages and CMS templates with the approved design. Check desktop, tablet, mobile and widths between them. Test wrapping, spacing, image crops and horizontal overflow. [MDN responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
- [ ] Verify shared component variants and instance content, especially headings, images, links and CTA labels. Check CMS empty states and long titles. [Lumos components](https://timothyricks.notion.site/Components-28d2df07d1a480a5a176d4fec40a573e)
- [ ] Check navigation, anchors, external links, downloads and agreed redirects. Resolve or record placeholders before production.

## Accessibility and interactions

- [ ] Run the Designer Audit panel, then check heading order, contrast, zoom, alt text, labels, keyboard navigation and visible focus manually. Open and close menus, overlays and sliders by keyboard where applicable. [Webflow Audit panel](https://help.webflow.com/hc/en-us/articles/33961313088531-Intro-to-the-Audit-panel) · [W3C Easy Checks](https://www.w3.org/WAI/test-evaluate/preliminary/)
- [ ] Use approved test data to verify form delivery, validation, success and error messages. Check required fields and confirm any agreed integrations. [GOV.UK Design System](https://design-system.service.gov.uk/)

## Performance, search and release

- [ ] Test representative pages under mobile conditions. Review slow or oversized media and layout shifts. Record lab results and field Core Web Vitals where available. [Core Web Vitals](https://web.dev/articles/vitals)
- [ ] Check titles, descriptions, crawlable links, CMS metadata, sitemap and the intended indexing state for production and staging. [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [ ] Confirm the production target and publishing authorization. After an authorized publish, smoke-test key pages, links and forms on the live domain.

See [build conventions](conventions.md) for the rules behind these checks.
