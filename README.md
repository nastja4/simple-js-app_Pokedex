# Pokédex

A small JavaScript web app that loads the first 150 Pokémon from the [PokéAPI](https://pokeapi.co/) and shows their details in a modal.

> **Archived course project (2023).** Built with plain JavaScript, without a framework.

**Live demo:** [nastja4.github.io/simple-js-app_Pokedex](https://nastja4.github.io/simple-js-app_Pokedex/)

<img src="docs/screenshots/list.png" alt="Pokémon list in a responsive grid" width="600">

<img src="docs/screenshots/details.png" alt="Pokémon details in a modal" width="600">

## Features

- Loads data from the PokéAPI with the Fetch API and promises
- Responsive grid of Pokémon with their images
- Details modal with height, weight, attack, defence and types
- Repository pattern in an IIFE (immediately invoked function expression) to keep the data private

## Tech stack

HTML, CSS, JavaScript, Bootstrap 4, ESLint, Stylelint.

## Running it locally

No build step is needed. Clone the repository and open `index.html` in your browser:

```shell
git clone https://github.com/nastja4/simple-js-app_Pokedex.git
cd simple-js-app_Pokedex
```
