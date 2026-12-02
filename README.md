# ProductsManager

> Products CRUD app - list, view, add, edit and delete products through a REST API - built with Flutter and Dio.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![API](https://img.shields.io/badge/API-REST%20%2B%20Dio-000000)
![Platform](https://img.shields.io/badge/Platform-Mobile-0175C2)

## What is it?

A Flutter app for managing products (name, price, image) against a remote REST API: list them with pull-to-refresh, view details, add new ones, edit and delete with confirmation.

## Features

- Product list with pull-to-refresh and cached images
- Detail view with name, price in Indonesian rupiah (Rp) and image
- Add / edit form with validation (name required, price must be an integer)
- Delete with a confirmation dialog
- New products get an auto-generated image from ui-avatars

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.7.0 <3.0.0`) |
| HTTP | `dio` (unpinned, lock 3.0.10) |
| Images | `cached_network_image` (unpinned, lock 2.5.0) |
| API | Remote REST API on Heroku (`belanja-api.herokuapp.com`, via `--dart-define=BASE_URL_API`) |

## Getting started

**Prerequisites:** Flutter (Dart 2 era).

```bash
git clone https://github.com/MuhammadGamalHamam/ProductsManager.git
cd ProductsManager
flutter pub get
flutter run --dart-define=BASE_URL_API=http://belanja-api.herokuapp.com
```

The API base URL comes from the `BASE_URL_API` dart-define (see `.vscode/launch.json`) - without it the app has no URL to call.

## Project structure

```
lib/
  main.dart              # Entry point
  app.dart               # MaterialApp + routes (Home, Detail, Form)
  data/model/product.dart   # Product: id, name, price, imageUrl
  data/api/belanja_api.dart # Dio calls: GET/POST/PUT/DELETE /products
  screen/home/           # Product list (FutureBuilder + pull-to-refresh)
  screen/detail/         # Detail view (no API call, shows passed product)
  screen/form/           # Add/edit form + validators
  widget/product_card.dart  # List item: image, name, price, edit/delete
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
