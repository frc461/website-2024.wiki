# Setting Up the Server

FRC 461 Website 2024 uses ruby 3.3.1 and rails 7.1.4.

## Installing Packages

```bash
bundle install
yarn install
```

## Generating the Seed Data

To generate seed data required to get the server running run the following commands:

The database must be running in order for the command to work.

```bash
rails db:seed
```
