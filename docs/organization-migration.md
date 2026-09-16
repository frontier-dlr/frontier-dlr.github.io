# Organization site migration (prepared, not published)

Target organization: `frontier-dlr` (name availability must be confirmed at creation).
Target public repository: `frontier-dlr/frontier-dlr.github.io`.
Target website: `https://frontier-dlr.github.io/`.

This branch is a prepared copy for the new repository. Do not merge it into the
existing `rik-yosh/frontier-dlr` main branch: its canonical URLs point to the new
host, which must be published first. The current public site remains unchanged.

## Remaining steps

1. The owner creates the organization using GitHub Free and confirms its exact name.
2. Create the public `frontier-dlr.github.io` repository in that organization.
3. Install/authorize the existing ChatGPT Codex Connector for that organization
   and repository, approving only the access needed for site maintenance.
4. Copy this branch, including its existing assets, into the new repository.
   If the organization name differs, update all target URLs before copying.
5. In the new repository, set Pages to Deploy from a branch, main, /(root).
6. Confirm publication of all 14 pages, language links, icons, and calendars.
7. Only after the new site is live, add a bilingual move notice and matching-page
   links on the old site; retain old program URLs so existing links remain useful.
8. Verify the new property in Search Console and request indexing of its root.

## Prepared changes

- Root-based canonical, language alternate, sitemap and calendar links.
- Existing square PNG logos declared consistently across all pages.
- Localized WebSite structured data and site name metadata on the homepage.
- Web manifest with a name and correct relative icon paths; valid robots.txt.
- Existing homepage artwork, Japanese overview and archived programs retained.
- Calendar UIDs retained to identify the same symposium after migration.

Organization/repository creation and Pages administration are not available in
the connected GitHub tool set. No organization has been created by this branch.

References:
- https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/creating-a-new-organization-from-scratch
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://developers.google.com/search/docs/appearance/favicon-in-search
- https://developers.google.com/search/docs/appearance/site-names
