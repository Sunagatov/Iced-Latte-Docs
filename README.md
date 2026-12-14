# Iced Latte — Product Documentation

Use this index to find the web pages, API contracts and tests for the Iced Latte coffee marketplace.

<p>
  <a href="https://buymeacoffee.com/lucky_1uck">
    <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
  </a>
</p>

## Project repositories

| Area | Repository |
| --- | --- |
| Backend API | [Iced-Latte](https://github.com/Sunagatov/Iced-Latte) |
| Web frontend | [Iced-Latte-Frontend](https://github.com/Sunagatov/Iced-Latte-Frontend) |
| Automated QA | [Iced-Latte-QA](https://github.com/Sunagatov/Iced-Latte-QA) |

[Visit the application](https://iced-latte.uk).

## Feature index

The original requirement IDs map to the current implementation. Start with
the relevant page or OpenAPI file to check request fields and responses.

| ID | Feature | Public reference |
| --- | --- | --- |
| E1 | Home page and catalogue | [Storefront](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/src/app/page.tsx) · [Product API](https://github.com/Sunagatov/Iced-Latte/blob/development/src/main/resources/api-specs/product-openapi.yaml) |
| E2 | Product details | [Product page](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/src/app/product/%5Bid%5D/page.tsx) |
| E3 | Shopping cart | [Cart page](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/src/app/cart/page.tsx) · [Cart API](https://github.com/Sunagatov/Iced-Latte/blob/development/src/main/resources/api-specs/cart-openapi.yaml) |
| E4 | Favourites | [Favourites page](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/src/app/favourites/page.tsx) · [Favourites API](https://github.com/Sunagatov/Iced-Latte/blob/development/src/main/resources/api-specs/favorite-openapi.yaml) |
| E5 | Order administration | [Admin order endpoints](https://github.com/Sunagatov/Iced-Latte/blob/development/src/main/resources/api-specs/order-openapi.yaml) |
| E6 | Reviews and ratings | [Review API](https://github.com/Sunagatov/Iced-Latte/blob/development/src/main/resources/api-specs/product-review-openapi.yaml) |
| E7 | Sorting and filtering | [Catalogue parameters](https://github.com/Sunagatov/Iced-Latte/blob/development/src/main/resources/api-specs/product-openapi.yaml) |
| E8 | Checkout | [Checkout page](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/src/app/checkout/page.tsx) · [Payment API](https://github.com/Sunagatov/Iced-Latte/blob/development/src/main/resources/api-specs/payment-openapi.yaml) |
| E9 | Order history and status | [Orders page](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/src/app/orders/page.tsx) · [Order API](https://github.com/Sunagatov/Iced-Latte/blob/development/src/main/resources/api-specs/order-openapi.yaml) |
| E10 | Search | [Search component](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/src/features/products/components/search/SearchBar.tsx) · [Keyword filter](https://github.com/Sunagatov/Iced-Latte/blob/development/src/main/resources/api-specs/product-openapi.yaml) |

## Support and account updates

- **Support chat** · [Chat widget](https://github.com/Sunagatov/Iced-Latte-Frontend/tree/development/src/features/support-chat) and [conversation API](https://github.com/Sunagatov/Iced-Latte/blob/development/src/main/resources/api-specs/support-chat-openapi.yaml)
- **Cart, favourites and profile updates** · [Session synchronization](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/docs/architecture/session-sync.md) and [synchronization API](https://github.com/Sunagatov/Iced-Latte/blob/development/src/main/resources/api-specs/sync-openapi.yaml)

## Run and contribute

- Follow the [backend setup](https://github.com/Sunagatov/Iced-Latte/blob/development/docs/getting-started.md) to start the local services. Open `http://localhost:8083/api/docs/swagger-ui/index.html` after the backend starts.
- Use the [frontend setup](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/docs/getting-started.md) to connect the web app to the API.
- Check the [backend contribution guide](https://github.com/Sunagatov/Iced-Latte/blob/development/.github/CONTRIBUTING.md) or [frontend contribution guide](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/.github/CONTRIBUTING.md) before opening a pull request.
- Report issues in the [backend](https://github.com/Sunagatov/Iced-Latte/issues) or [frontend](https://github.com/Sunagatov/Iced-Latte-Frontend/issues) tracker.

The [backend licence](https://github.com/Sunagatov/Iced-Latte/blob/development/LICENSE) and [frontend licence](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/LICENSE) describe the terms for each component.
