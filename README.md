> [!WARNING]
> **Archived project, no longer maintained.** The original dependencies have known security vulnerabilities. Do not deploy it as is.
>
> In each project folder:
>
> - `package.json`: every library raised to its latest version (2026-12-26). **Not installed or tested**; the code may need migration before it runs on these versions.
> - Files named `*.old-security-bugs.*`: the original package and lock files the code was written for, **with known security bugs**.
>
> To run the original version locally, rename the old files back to their original names, then install from the lock file if there is one.

# FitCounter

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 17.0.8.

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `ng e2e` to execute the end-to-end tests via a platform of your choice. To use this command, you need to first add a package that implements end-to-end testing capabilities.

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI Overview and Command Reference](https://angular.io/cli) page.
