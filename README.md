# Awesome Restaurant Tech

A curated list of open-source software, libraries, datasets, and references for restaurants and kitchens. Focus on the back-of-house tooling that doesn't get listed elsewhere — recipe management, cost control, POS adapters, kitchen display systems, scheduling, food safety.

This list excludes consumer-facing apps (delivery aggregators, review platforms, etc.) and focuses on what the operator runs.

## Costing & menu engineering

- [menu-pricing-calc](https://github.com/mitchelinn/menu-pricing-calc) - Calculate menu prices from ingredient costs, recipe yields, target food cost %.
- [Open Cookbook](https://github.com/topics/cookbook) - Various community recipe-management projects.
- [pricedrop](https://github.com/topics/menu-engineering) - Various menu-engineering experiments.

Industry concepts to learn:
- [Boston Matrix for menu engineering](https://en.wikipedia.org/wiki/Menu_engineering) - Stars / Plowhorses / Puzzles / Dogs classification.
- [Theoretical food cost vs actual food cost](https://www.toasttab.com/restaurants/admin/blog/operations/food-cost-percentage) - The two numbers every operator tracks.

## Recipe formats & libraries

- [Recipe Markup Language (RecipeML)](https://en.wikipedia.org/wiki/RecipeML) - One of the older XML formats; rare but still seen.
- [schema.org Recipe](https://schema.org/Recipe) - The de-facto microdata standard for web-published recipes.
- [Open Recipe Format](https://github.com/openrecipeformat/openrecipeformat) - JSON-based, less common but cleaner.
- [recipe-scrapers](https://github.com/hhursev/recipe-scrapers) - Python library to extract recipes from cooking sites; great for building costing tools that ingest from the web.

## POS & ordering

- [Floreant POS](https://github.com/floreant) - Open-source restaurant POS (Java).
- [unicenta oPOS](https://github.com/jjg/unicenta) - Forks of the popular openbravo POS.
- [POS-related schemas (NRF ARTS)](https://nrf.com/resources/retail-technology-standards) - Industry data exchange formats.
- [Toast / Square / Lightspeed APIs](https://developer.toasttab.com/) - Closed-source but documented; community wrappers exist.

## Kitchen display & ticketing

- [KDS-related projects](https://github.com/topics/kitchen-display-system) - Various community KDS implementations.
- [ESC/POS](https://github.com/topics/escpos) - The de-facto thermal printer protocol; many language bindings.
- [node-thermal-printer](https://github.com/Klemen1337/node-thermal-printer) - Node.js thermal printer driver.
- [python-escpos](https://github.com/python-escpos/python-escpos) - Python thermal printer driver.

## Scheduling

- [OptaPlanner](https://github.com/kiegroup/optaplanner) - General constraint-satisfaction solver; widely used for shift scheduling.
- [ScheduleX](https://github.com/topics/employee-scheduling) - Various community shift-scheduling projects.

## Inventory

- [InvenTree](https://github.com/inventree/InvenTree) - General inventory; adaptable to restaurant pantry tracking.
- [Open Food Facts API](https://world.openfoodfacts.org/data) - Free product database; useful for inventory by barcode.
- [GS1 standards](https://www.gs1.org/standards) - Authoritative source for barcode and traceability standards.

## License

[CC0 1.0](LICENSE) — public domain.
