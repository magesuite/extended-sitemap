# MageSuite_ExtendedSitemap

## Overview

- Module: `MageSuite_ExtendedSitemap`
- Namespace: `MageSuite\ExtendedSitemap`
- Package: `creativestyle/magesuite-extended-sitemap`
- GitLab repo: `magesuite/extended-sitemap`
- Project: reusable MageSuite module (built for P2G-932, HAAR-4254)
- Depends on (none declared in `module.xml`):
  - `Magento_Sitemap`: item providers that are extended and plugged
  - `Magento_Cms`: `cms_page` table extended in `db_schema.xml`, `cms_page_form` UI component
  - `Magento_Catalog`: product and category EAV attribute, `category_form` UI component
- Admin config: MageSuite tab, section `extended_sitemap` (store scope)
- ACL: `MageSuite_ExtendedSitemap::config_sitemap`
- Config reader: `Helper/Configuration.php`

## Summary

Extends Magento's XML sitemap generation in two ways: adds custom paths with priority and change frequency, configured per store view in the admin, and removes products, categories and CMS pages flagged with "Exclude from Sitemap". The exclusion flag is a store-scoped EAV attribute for products and categories and a global column on CMS pages.

## Features

### 1. Additional links (P2G-932)

- Why: the client needed URLs in the sitemap that no Magento entity provides
- Entry: `Model/ItemProvider/AdditionalLinks.php`, added as `additionalLinksProvider` to `Magento\Sitemap\Model\ItemProvider\Composite` `itemProviders` (global `etc/di.xml`); admin grid `Block/System/Form/Field/AdditionalLinks.php`
- Config: `extended_sitemap/configuration/additional_links_enabled` (default `0`), `extended_sitemap/configuration/additional_links` (JSON rows `path`, `priority`, `changeFrequency`; `ArraySerialized` backend)
- Logic:
  - read per store (IPET-739), one sitemap item per row; the path is relative and Magento prefixes the store base URL
- Gotchas:
  - enabled with no rows ever saved: `Helper/Configuration::getAdditionalLinks()` passes `null` to `Json::unserialize()`, which throws, and sitemap generation for that store fails
  - priority and change frequency are free text, not validated

### 2. Exclude from sitemap (HAAR-4254)

- Why: exclude duplicate and unwanted URLs from `sitemap.xml`
- Entry: `after` plugins on `getItems()` of `Magento\Sitemap\Model\ItemProvider\Product`, `Category`, `CmsPage`: `Plugin/Magento/Sitemap/Model/ItemProvider/Exclude*FromSitemap.php`, global `etc/di.xml`, sortOrder 100
- DB: EAV attribute `is_excluded_from_sitemap` (int, boolean, store scope) for products (added to the default group of every attribute set) and categories (group General Information), `Setup/Patch/Data/AddSitemapExclusionAttribute.php`; column `cms_page.is_excluded_from_sitemap` with index (`etc/db_schema.xml`)
- Logic:
  - each plugin loads the IDs of flagged entities (product and category collections for the store) and unsets them from the provider's result
  - admin toggles: `view/adminhtml/ui_component/category_form.xml` and `cms_page_form.xml`; products get the field through the attribute set
- Gotchas:
  - relies on Magento keying provider items by entity ID; if a provider changes its keys, exclusion stops silently
  - the CMS flag is one value per page, not per store view
  - attribute sets created after the patch ran do not get the product attribute automatically

## Tests

- `Test/Integration/Model/ItemProvider/`: `AdditionalLinksTest` (links from config), `ProductTest`, `CategoryTest` (incl. exclusion only in a second store), `CmsPageTest` (with and without excluded entities); fixtures in `Test/_files/`
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-extended-sitemap/Test/Integration/` (run as in `mgs-cli`)
- Not covered: additional links enabled with empty config
