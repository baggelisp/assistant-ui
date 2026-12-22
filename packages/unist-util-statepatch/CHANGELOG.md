# unist-util-statepatch

## 0.1.1

### Patch Changes

- [#11553](https://github.com/assistant-ui/assistant-ui/pull/11553) [`fe05461`](https://github.com/assistant-ui/assistant-ui/commit/fe05461a2eabe7a5c664c2d23d40048407b22b92) - fix: diff and apply object keys named like `Object.prototype` members (`toString`, `constructor`, `__proto__`) as ordinary keys, so removing one is sent and adding `__proto__` no longer sets the prototype. ([@partik03](https://github.com/partik03))

## 0.1.0

### Minor Changes

- [#11484](https://github.com/assistant-ui/assistant-ui/pull/11484) [`5453462`](https://github.com/assistant-ui/assistant-ui/commit/545346208450cf7359a1cf15c9906f5b5fe10dac) - <!-- caret-break: intended --> ([@Yonom](https://github.com/Yonom))
  
  First release: `applyStatepatch` applies statepatch operations to a unist tree with structural sharing, and `diffTrees` diffs two trees into them, sending growing text and lists as appends; `appendText`, `insertChild` and `setField` write operations by hand.
