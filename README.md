# Weird pnpm + Angular 21.2.2 issue reproduction

## Environment:

```
Angular CLI       : 21.2.1
Angular           : 21.2.2
Node.js           : 22.18.0
Package Manager   : pnpm 10.32.0
Operating System  : darwin x64

┌───────────────────────────┬───────────────────┬───────────────────┐
│ Package                   │ Installed Version │ Requested Version │
├───────────────────────────┼───────────────────┼───────────────────┤
│ @angular/build            │ 21.2.1            │ 21.2.1            │
│ @angular/cli              │ 21.2.1            │ 21.2.1            │
│ @angular/common           │ 21.2.2            │ 21.2.2            │
│ @angular/compiler         │ 21.2.2            │ 21.2.2            │
│ @angular/compiler-cli     │ 21.2.2            │ 21.2.2            │
│ @angular/core             │ 21.2.2            │ 21.2.2            │
│ @angular/forms            │ 21.2.2            │ 21.2.2            │
│ @angular/platform-browser │ 21.2.2            │ 21.2.2            │
│ @angular/router           │ 21.2.2            │ 21.2.2            │
│ ng-packagr                │ 21.2.0            │ 21.2.0            │
│ rxjs                      │ 7.8.2             │ 7.8.2             │
│ typescript                │ 5.9.3             │ 5.9.3             │
│ zone.js                   │ 0.16.1            │ 0.16.1            │
└───────────────────────────┴───────────────────┴───────────────────┘
```

## Steps to reproduce:

- Clone this repo
- run `pnpm i`
- run `ng test`

The unique test fails with the following error:

```
Chrome Headless 145.0.0.0 (Mac OS 10.15.7) TestTextArea should construct FAILED
	TypeError: Cannot read properties of null (reading 'firstCreatePass')
	    at providersResolver (node_modules/.pnpm/@angular+core@21.2.2_@angular+compiler@21.2.2_rxjs@7.8.2_zone.js@0.16.1/node_modules/@angular/core/fesm2022/_debug_node-chunk.mjs:16542:13)
	    at Object.definition.providersResolver (node_modules/.pnpm/@angular+core@21.2.2_@angular+compiler@21.2.2_rxjs@7.8.2_zone.js@0.16.1/node_modules/@angular/core/fesm2022/_debug_node-chunk.mjs:16707:65)
	    at initializeDirectives (node_modules/.pnpm/@angular+core@21.2.1_@angular+compiler@21.2.1_rxjs@7.8.2_zone.js@0.16.1/node_modules/@angular/core/fesm2022/_debug_node-chunk.mjs:7869:11)
	    at resolveDirectives (node_modules/.pnpm/@angular+core@21.2.1_@angular+compiler@21.2.1_rxjs@7.8.2_zone.js@0.16.1/node_modules/@angular/core/fesm2022/_debug_node-chunk.mjs:7830:5)
	    at directiveHostFirstCreatePass (node_modules/.pnpm/@angular+core@21.2.1_@angular+compiler@21.2.1_rxjs@7.8.2_zone.js@0.16.1/node_modules/@angular/core/fesm2022/_debug_node-chunk.mjs:8080:5)
	    at ɵɵelementStart (node_modules/.pnpm/@angular+core@21.2.1_@angular+compiler@21.2.1_rxjs@7.8.2_zone.js@0.16.1/node_modules/@angular/core/fesm2022/_debug_node-chunk.mjs:14107:41)
	    at ɵɵelement (node_modules/.pnpm/@angular+core@21.2.1_@angular+compiler@21.2.1_rxjs@7.8.2_zone.js@0.16.1/node_modules/@angular/core/fesm2022/_debug_node-chunk.mjs:14144:3)
	    at TestComponent2_Template (ng:///TestComponent2.js:6:21)
	    at executeTemplate (node_modules/.pnpm/@angular+core@21.2.1_@angular+compiler@21.2.1_rxjs@7.8.2_zone.js@0.16.1/node_modules/@angular/core/fesm2022/_debug_node-chunk.mjs:5111:5)
	    at renderView (node_modules/.pnpm/@angular+core@21.2.1_@angular+compiler@21.2.1_rxjs@7.8.2_zone.js@0.16.1/node_modules/@angular/core/fesm2022/_debug_node-chunk.mjs:5510:7)
Chrome Headless 145.0.0.0 (Mac OS 10.15.7): Executed 1 of 1 (1 FAILED) (0.365 secs / 0.358 secs)
```
Then, 

- remove the `pnpm-workspace.yaml` file: `rm pnpm-workspace.yaml`
- remove the node_modules directory= `rm -rf ./node_modules`
- run `pnpm i`
- run `ng test`

The test passes.

So the presence of the `pnpm-workspace.yaml` file seems to prevent the tests to pass correctly, despite the fact that this file simply prevents the postinstall scripts to be executed, just like when it's absent, but without writing a warning to the console.

Besides, if you rollback to Angular 21.2.1 and then redo all this reproduction, the tests pass.
