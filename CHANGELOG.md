# Changelog

What changed in each version of `@sharadox/turborepo-configuration-web-library`, newest first.

## 0.1.6

Libraries get a test:end-to-end task: the visual tests of their pieces' fixtures, served from the source, with PORT passed through.

## 0.1.5

Actions named by their verb: the tasks follow the scripts' new names, `documentation` → `documentation:build` and `development` → `development:start` (inputs, outputs and settings unchanged).

## 0.1.4

Workflows from git-hub-action-library v0.2.2: npm Trusted Publishing only

## 0.1.3

A Next.js application's build waits for its type check: `next typegen` writes into .next while `next build` clears it, so running both at once lost the route types now and then.

## 0.1.2

End-to-end tests receive PORT, so several CI runners on one machine each use their own port.

## 0.1.1

- American English; engines follows the Node.js LTS (#1)

## 0.1.0

- Start turborepo-configuration-web-library (0.1.0)
