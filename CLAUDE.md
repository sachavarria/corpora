# CLAUDE.md

Guide for AI assistants working with the Corpora repository.

## Project Overview

Corpora is a collection of ~340 static JSON data files organized into 31 categories under the `data/` directory. It is a language-neutral data repository (not a software library) designed for rapid prototyping, creative projects, and educational use. Licensed under CC0 (public domain).

**Repository**: https://github.com/dariusk/corpora

## Repository Structure

```
corpora/
├── data/                    # All data files (31 categories, ~340 JSON files)
│   ├── animals/             # Dog/cat/horse breeds, birds, dinosaurs
│   ├── archetypes/          # Story characters, events, settings
│   ├── architecture/        # Rooms, passages
│   ├── art/                 # Art movements
│   ├── books/               # Academic subjects, bestsellers
│   ├── colors/              # Web colors, Crayola, Pantone
│   ├── corporations/        # Fortune 500, DJIA, NASDAQ, charities
│   ├── divination/          # Tarot, zodiac, hexagrams
│   ├── film-tv/             # Movies, TV shows, Netflix categories
│   ├── foods/               # Fruits, vegetables, breads, beers
│   ├── games/               # Board/card/video games, Pokémon
│   ├── geography/           # Countries, capitals, cities, regions
│   ├── governments/         # Government systems and structures
│   ├── humans/              # Names, occupations, descriptions
│   ├── instructions/        # Recipes, procedures
│   ├── materials/           # Metals, fabrics, gemstones
│   ├── mathematics/         # Mathematical concepts
│   ├── medicine/            # Ailments, drugs, treatments
│   ├── music/               # Instruments, genres, artists
│   ├── mythology/           # Gods, creatures, legends
│   ├── objects/             # Everyday items
│   ├── plants/              # Flora types
│   ├── psychology/          # Psychological concepts
│   ├── religion/            # Deities, concepts
│   ├── science/             # Elements, biology, physics
│   ├── societies_and_groups/# Organizations, cultures
│   ├── sports/              # Games, teams, athletes
│   ├── technology/          # Social media, computer sciences
│   ├── transportation/      # Vehicles
│   ├── travel/              # Travel-related
│   └── words/               # Adjectives, nouns, verbs (largest category)
├── .github/workflows/test.yml  # GitHub Actions CI
├── .editorconfig            # 2-space indent, LF, UTF-8
├── .travis.yml              # Legacy CI (superseded by GitHub Actions)
├── Gruntfile.js             # JSON lint task runner
├── package.json             # Node.js dev dependencies (grunt, jsonlint)
└── README.md                # Project documentation
```

## JSON File Conventions

Every JSON data file must follow these rules:

1. **Valid JSON** - Files are validated by `grunt-jsonlint` in CI
2. **`description` field required** - Every file must have a top-level `"description"` string explaining its contents
3. **No duplicate values** - Checked by `jsonchecker` in CI (exception: `data/words/verbs_with_conjugations.json`)
4. **~1000 items max** - Files should contain at most ~1000 entries
5. **UTF-8 encoding** with special characters preserved
6. **2-space indentation** (per `.editorconfig`)

### Common JSON Patterns

**Simple list** (most files follow this):
```json
{
  "description": "A list of cat breeds",
  "cats": [
    "Abyssinian",
    "Aegean"
  ]
}
```

**Objects with metadata**:
```json
{
  "description": "A list of sandwiches",
  "sandwiches": [
    {
      "name": "Sandwich Name",
      "description": "...",
      "origin": "Country"
    }
  ]
}
```

**With source attribution**:
```json
{
  "description": "...",
  "source": "https://example.com/source-url",
  "items": [...]
}
```

### Naming Conventions

- **File names**: lowercase with underscores (e.g., `first_names.json`, `hot_peppers.json`)
- **Top-level data key**: typically a pluralized noun matching the file's subject (e.g., `"cats"` in `cats.json`)
- **Object keys**: snake_case

## Development Workflow

### Prerequisites

- Node.js (10.x+)
- Python 3.8+ (for `jsonchecker`)

### Setup

```bash
npm install
pip install jsonchecker
```

### Validation Commands

```bash
# Lint all JSON files
grunt

# Run the full CI test suite
npm test

# Check for duplicate values (manually)
jsonchecker data --values --quiet
```

### CI Pipeline (GitHub Actions)

Triggered on every push and pull request. The pipeline:

1. Runs `grunt` to validate all JSON files via `jsonlint`
2. Runs `jsonchecker data --values --quiet` to detect duplicate values
   - `data/words/verbs_with_conjugations.json` is excluded (has intentional duplicates)

A failing CI means either malformed JSON or duplicate values in a data file.

## Contributing Data

- All submissions are via pull request
- All data must be CC0 licensed (public domain)
- Files must pass `jsonlint` validation
- Include a `"description"` field in every file
- Keep files to ~1000 items or fewer
- Optionally include a `"source"` field for attribution

## Key Things to Know

- This is a **data-only** repository. The only code is build/test tooling (`Gruntfile.js`, CI configs).
- There are **no unit tests** beyond JSON validation and duplicate checking.
- The project is **language-neutral** - JSON files are consumable by any language.
- **No complex build or deployment pipeline** - the only CI step is validating JSON.
- File naming uses a mix of underscores and hyphens (e.g., `film-tv/` directory but `first_names.json` files) - match the convention of the surrounding directory.
