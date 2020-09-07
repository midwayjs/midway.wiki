
Dependency Injection And directory structure. , so you can Place your code at will , but we still Several common directory structures are recommended. .

## The simplest directory structure

In this structure, all files can be placed in the src Directory. In quick start projects or small-volume code, we often use this structure, our scaffolding also uses this method.

The following is the simplest structure of a function. The core includes f.yml Standardize the function information configuration file and the project structure of TypeScript.

```
.
├── f.yml           # standard specification file
├── package.json    # project dependencies
├── src
│   └── index.ts    # function entry
└── tsconfig.json
```

## Directory structure of medium-sized projects

As the amount of code increases, subdirectories are required to standardize our code. For functions, function portals and dependent services are common, so the following directory structure is available.

```
.
├── f.yml             # standard specification file
├── package.json      # project dependencies
├── src
│   ├── function          # function entry
│   │   └── index.ts
│   └── service           # DI services directory
│       └── userService.ts
└── tsconfig.json
```

This directory can maintain relatively good isolation and scalability as the amount of code increases.