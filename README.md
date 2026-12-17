<div align="center">
  <h1>Iced Latte · Product Documentation</h1>
  <p><strong>☕ Follow a marketplace feature from the storefront to its API contract and tests.</strong></p>
  <p>
    <a href="https://iced-latte.uk/">🌐 Storefront</a> ·
    <a href="#feature-index">📚 Feature index</a> ·
    <a href="https://github.com/Sunagatov/Iced-Latte">⚙️ API</a> ·
    <a href="https://github.com/Sunagatov/Iced-Latte-Frontend">🎨 Frontend</a>
  </p>
  <p>
    <a href="https://github.com/Sunagatov/Iced-Latte/tree/development/src/main/resources/api-specs"><img alt="OpenAPI" src="https://img.shields.io/badge/OpenAPI-357A38?style=flat-square"></a>
    <a href="https://github.com/Sunagatov/Iced-Latte-Frontend/tree/development/e2e"><img alt="Browser tests" src="https://img.shields.io/badge/Browser_tests-245CA6?style=flat-square"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

## 🛒 Trace a cart change

1. Open the [cart page](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/src/app/cart/page.tsx) to locate the customer action.
2. Compare its request and response with the [cart contract](https://github.com/Sunagatov/Iced-Latte/blob/development/src/main/resources/api-specs/cart-openapi.yaml).
3. Check the [API tests](https://github.com/Sunagatov/Iced-Latte/tree/development/src/test) and [browser scenarios](https://github.com/Sunagatov/Iced-Latte-Frontend/tree/development/e2e) for coverage.

For a reproducible setup, pair the [API release](https://github.com/Sunagatov/Iced-Latte/releases/tag/v2026.12.15) with the [storefront release](https://github.com/Sunagatov/Iced-Latte-Frontend/releases/tag/v2026.12.15).

## Project repositories

| Area | Repository |
| --- | --- |
| Backend API | [Iced-Latte](https://github.com/Sunagatov/Iced-Latte) |
| Web frontend | [Iced-Latte-Frontend](https://github.com/Sunagatov/Iced-Latte-Frontend) |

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

## Local evaluation

The [MIT license](LICENSE) covers this documentation repository. It grants no rights
to the separately licensed [backend](https://github.com/Sunagatov/Iced-Latte/blob/development/LICENSE)
or [frontend](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/LICENSE).
Both applications use the Iced Latte Personal Evaluation License 2026. Section 2
permits private local evaluation and learning.

- Follow the [backend setup](https://github.com/Sunagatov/Iced-Latte/blob/development/docs/getting-started.md) to start the local services. Open `http://localhost:8083/api/docs/swagger-ui/index.html` after the backend starts.
- Use the [frontend setup](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/docs/getting-started.md) to connect the web app to the API.
- Read the [backend contribution guide](https://github.com/Sunagatov/Iced-Latte/blob/development/.github/CONTRIBUTING.md) or [frontend contribution guide](https://github.com/Sunagatov/Iced-Latte-Frontend/blob/development/.github/CONTRIBUTING.md) before proposing work.
- Report issues in the [backend](https://github.com/Sunagatov/Iced-Latte/issues) or [frontend](https://github.com/Sunagatov/Iced-Latte-Frontend/issues) tracker.

## Contributions

Only [Zufar Sunagatov](mailto:zufar.sunagatov@gmail.com) can authorize contributions and approve merges in the official
repositories. Email him your GitHub username, the repository, the proposed scope and
the intended workflow. Wait for his signed written approval before starting work
for submission. For approved pull requests, branch from and target `development`.

[GitHub’s Terms of Service, section D.5](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users)
allow viewing and forking on GitHub. A fork or an issue assignment does not authorize a
contribution. For the backend and frontend, read sections 3, 6 and 7 of the applicable
license for reserved uses, platform rights and the intellectual property assignment
on submission. The approval process for this documentation repository leaves its
MIT license intact.
