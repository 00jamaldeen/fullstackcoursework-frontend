# After School Activities Frontend

The frontend is a responsive, single-page application built with plain HTML, CSS, and Vue 3 from the Vue CDN. It displays lessons, supports searching and sorting, filters by teacher, and provides a shopping cart and checkout form.

## Run locally

Serve this directory with a static web server, such as the VS Code Live Server extension, and open `index.html`. The page loads Vue from a CDN and requests lesson data, teacher data, and images from the backend API.

The API base URL is configured in the Vue `data()` object in `index.html`:

```js
apiBaseUrl: 'https://m01138451-after-school.onrender.com',
```

To use a backend running locally, change it to:

```js
apiBaseUrl: 'http://localhost:3000',
```

The backend setup instructions and API routes are documented in [the backend README](../backend/README.md).

## Features

- Browse lessons and see their location, teacher, price, and available spaces.
- Search lessons and sort the results.
- Filter lessons by teacher.
- Add lessons to the cart, remove them, and see quantities and totals.
- Validate the customer name and phone number before submitting an order.
- Save orders and update lesson spaces through the backend API.

## Deployment

This frontend has no build step. Deploy the static files to a static hosting service such as GitHub Pages. Before publishing, make sure `apiBaseUrl` points to the deployed backend and that the backend allows requests from the frontend origin.
