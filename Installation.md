# Installation

To configure this monorepo, there are some prerequisites:

## Clone
- Clone the repository

## pnpm
- Install `pnpm` globally if you don't have it : https://pnpm.io/installation
- Check if `pnpm` is correctly installed:

```
pnpm -v
> 8.15.6
```

## nvm
- Install `nvm` if you don't have it: https://github.com/nvm-sh/nvm
- Add Node 16, 18 and 20 with `nvm`

```
nvm install 16
nvm install 18
nvm install 20
```

- For now, use Node 18

```
nvm use 18
```

## nx
- You can use `nx` with `pnpm` or install it globally: https://nx.dev/getting-started/installation#installing-nx-globally

## First install
- Run `pnpm install`

## First lint and build
- Lint and Build all librairies for the first time: `nx run-many -t lint build --exclude docs`

