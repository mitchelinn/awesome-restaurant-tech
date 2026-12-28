# Awesome Restaurant Tech

A curated list of open-source software, libraries, datasets, and references for restaurants and kitchens. Focus on the back-of-house tooling that doesn't get listed elsewhere — recipe management, cost control, POS adapters, kitchen display systems, scheduling, food safety.

This list excludes consumer-facing apps (delivery aggregators, review platforms, etc.) and focuses on what the operator runs.

## Contents

- [Costing & menu engineering](#costing--menu-engineering)
- [Recipe formats & libraries](#recipe-formats--libraries)
- [POS & ordering](#pos--ordering)
- [Kitchen display & ticketing](#kitchen-display--ticketing)
- [Scheduling](#scheduling)
- [Inventory](#inventory)
- [Food safety & traceability](#food-safety--traceability)
- [Data & datasets](#data--datasets)
- [References](#references)

## Costing & menu engineering

- [menu-pricing-calc](https://github.com/mitchelinn/menu-pricing-calc) - Calculate menu prices from ingredient costs, recipe yields, target food cost %.
- [Open Cookbook](https://github.com/topics/cookbook) - Various community recipe-management projects.
- [Order Split supplier price check](https://github.com/vvsilky/order-split-skills) - Compare quoted and invoiced costs per bottle or gram, separating price increases from extra stock bought in whole cases.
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

## Food safety & traceability

- [HACCP templates](https://www.fda.gov/food/hazard-analysis-critical-control-point-haccp/haccp-principles-application-guidelines) - Authoritative reference for hazard analysis programs.
- [FSMA Rule 204 (US food traceability)](https://www.fda.gov/food/food-safety-modernization-act-fsma/fsma-final-rule-requirements-additional-traceability-records-certain-foods) - Compliance reference.
- [Open Food Network](https://github.com/openfoodfoundation/openfoodnetwork) - Open-source platform for short food supply chains.

## Data & datasets

- [USDA FoodData Central](https://fdc.nal.usda.gov/) - Authoritative nutritional data; CSV / JSON downloads.
- [Open Food Facts](https://world.openfoodfacts.org/data) - Crowd-sourced food product data.
- [What's Cooking dataset (Kaggle)](https://www.kaggle.com/c/whats-cooking) - Recipe ingredient → cuisine classification dataset.
- [Recipe1M+](http://im2recipe.csail.mit.edu/) - Million-recipe dataset for recipe parsing research.

## References

- [Restaurant Profitability Toolkit (NRA)](https://restaurant.org/) - National Restaurant Association resources.
- [On Food and Cooking (Harold McGee)](https://en.wikipedia.org/wiki/On_Food_and_Cooking) - The technical reference.
- [The Professional Chef (CIA)](https://en.wikipedia.org/wiki/The_Professional_Chef) - Recipe ratios and yields, used for testing costing tools.

## Contributing

PRs welcome. Each entry must:

1. Be open source, freely usable, or be an authoritative reference.
2. Specifically address restaurant or kitchen operations (not general CRM, scheduling, or finance unless the doc covers the restaurant adaptation).
3. Be currently maintained or be a stable spec/reference.

## License

[CC0 1.0](LICENSE) — public domain.
