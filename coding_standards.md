# Coding Standards — onecx-bookmark-ui

In this project, the main business topic is bookmark management.

## Architecture

```text
src/app/
  app.module.ts                         # Application module
  app.component.ts                      # Root component
  app-entrypoint.component.ts           # Standalone entrypoint
  onecx-bookmark.remote.module.ts       # Module Federation remote bootstrap
  bookmark/
    bookmark.module.ts                  # Feature module and routes
    bookmark.routes.ts                  # Overview and configure routes
    bookmark-overview/                  # Bookmark overview and NgRx state
    bookmark-configure/                 # Bookmark configuration and NgRx state
    bookmark-detail/                    # Create/edit/view dialog
    bookmark-delete/                    # Delete confirmation dialog
    bookmark-export/                    # Export dialog
    bookmark-import/                    # Import dialog
    bookmark-sort/                      # Bookmark sorting dialog
    bookmark-image/                     # Bookmark image preview component
  remotes/
    bookmark-list/                      # Active bookmark remote list
    manage-bookmark/                    # Manage bookmark remote and dialog
  shared/
    generated/                          # ⚠️ Auto-generated API layer; do not edit
    utils/                              # Shared utilities, resolvers and providers
src/assets/
  api/                                  # OpenAPI definition used by apigen
  i18n/                                 # Translation resources
src/environments/
```

## Generated API layer

The contents of `src/app/shared/generated/` are generated from `src/assets/api/openapi-bff.yaml`. Do not edit generated files directly. Change the API specification or generation configuration, then run `npm run apigen`.

## Code style

The project uses Prettier and ESLint with the flat config in `eslint.config.mjs`.

- Component selectors use the `app-` prefix and kebab-case: `app-bookmark-overview`.
- Directive selectors use the `app` prefix and camelCase.
- Components are standalone and use `ChangeDetectionStrategy.OnPush`.
- Dependency injection uses `inject()`.
- `@typescript-eslint/no-explicit-any` is disabled, but precise types and narrow interfaces are preferred.
- English is used for comments, documentation and test names.

### Import order

Keep imports in this order:

1. Angular
2. RxJS interop
3. RxJS
4. Third-party packages
5. OneCX packages
6. Local application imports

Separate every section with a blank line. Combine imports from the same module and keep names alphabetically ordered.

## HTML and accessibility

Every interactive element, including `p-button`, `input`, links and controls, must have an `id`, `[ariaLabel]` and `[pTooltip]` where applicable.

Bookmark element IDs use the `bm_` prefix. Follow the existing structure:

- overview: `bm_overview_<area>`
- configure: `bm_configure_<area>`
- detail: `bm_detail_<area>`
- delete: `bm_delete_<area>`
- export/import/sort: `bm_export_`, `bm_import_`, `bm_sort_`
- remote manage component: `bm_create_update_<area>`
- calculated row values: `[id]="'bm_overview_data_' + bookmark.scope + '_' + i"`

```html
<p-button
  id="bm_configure_table_reload_button"
  [ariaLabel]="'ACTIONS.SEARCH.RELOAD' | translate"
  [pTooltip]="'ACTIONS.SEARCH.RELOAD' | translate"
  (onClick)="reload()"
/>
```

Do not hard-code user-visible text. Use i18n keys and the portal translation pipeline.

## Angular patterns

- Use `@if`, `@for` and `@switch` in templates.
- Do not add `NgIf`, `NgForOf`, `NgSwitch`, `CommonModule` or `BrowserModule` when a standalone component can use Angular control flow or a specific pipe/import.
- Bind signal values directly, for example `[prop]="visible()"`.
- Convert observables to signals with `toSignal()` where template binding benefits from signals.
- Writable state is `signal<T>(...)` and derived state is `computed(...)`; mark both `readonly`.
- `computed()` must stay pure and must not write signals or access the DOM.
- Use `takeUntilDestroyed(this.destroyRef)` or Angular-native cleanup for subscriptions.
- Single-emission HTTP calls may use `.subscribe()`; cancellable HTTP pipelines use `Subject` plus `switchMap`.
- Use `Subject` for internal event streams. `EventEmitter` is reserved for `@Output()` or an external OneCX API contract.

### Existing API compatibility

The existing bookmark code still contains `@Input()`, `@Output()` and `@ViewChild()` decorators. Match the style of the file being changed until a dedicated API migration is requested.

Remote components and OneCX dialog implementations keep decorators when required by `ocxRemoteComponent`, `ocxRemoteWebcomponent` or the OneCX dialog protocol.

## NgRx patterns

Bookmark state follows the existing feature structure:

- overview: `bookmark-overview.actions.ts`, `.effects.ts`, `.reducer.ts`, `.selectors.ts`, `.state.ts`, `.view-model.ts`
- configure: `bookmark-configure.actions.ts`, `.effects.ts`, `.reducer.ts`, `.selectors.ts`, `.state.ts`, `.view-model.ts`

Dispatch typed actions for search, dialogs and view-state changes. Keep API calls and dialog orchestration in effects and derive component state through selectors and view models.

## Shared utilities

Shared utilities live under `src/app/shared/utils/`.

The existing `Utils` class exposes static helper methods:

```typescript
export class Utils {
  static mapping_error_status(status: number): number {
    return [400, 401, 403, 404, 500].includes(status) ? status : 0
  }

  static limitText(text: string | null | undefined, limit: number): string {
    if (!text) return ''
    return text.length < limit ? text : text.substring(0, limit) + '...'
  }
}
```

Do not replace this class with standalone exports when components or tests rely on `Utils`.

## Error handling

Use a single `exceptionKey` property for user-visible HTTP errors and map HTTP status codes through `Utils.mapping_error_status()`.

```typescript
public exceptionKey: string | undefined = undefined

catchError((err) => {
  this.exceptionKey = 'EXCEPTIONS.HTTP_STATUS_' + Utils.mapping_error_status(err.status) + '.BOOKMARK'
  console.error('calledMethodName', err)
  return of(undefined)
})
```

Always log the raw error with `console.error('calledMethodName', err)`.

## Slot mechanism

Inject `SlotService` and check whether a slot consumer is registered before rendering a slot:

```typescript
private readonly slotService = inject(SlotService)
public isProductComponentDefined$ = this.slotService.isSomeComponentDefinedForSlot('onecx-product-data')
```

Receive slot data through `EventEmitter` for `ocx-slot [outputs]` integrations. Subscribe with `takeUntilDestroyed(this.destroyRef)`.

## Remote components

Components in `src/app/remotes/` implement `ocxRemoteComponent` and `ocxRemoteWebcomponent`.

Keep `@Input()` for the remote configuration setter required by the web-component contract:

```typescript
@Input() set ocxRemoteComponentConfig(config: RemoteComponentConfig) {
  this.ocxInitRemoteComponent(config)
}
```

Apply the supplied base URL to OneCX API configuration and initialize remote configuration consistently.

## OneCX patterns

- Use `PortalMessageService` for user-visible success, warning and error messages.
- Do not import `ToastModule` or place a toast outlet in application templates.
- Use `PortalDialogService` and OneCX dialog interfaces for bookmark dialogs.
- Use `providePermissionService()` and OneCX translation testing providers in tests.
- Verify public APIs against the installed `@onecx/*` packages before changing imports or component inputs.

## Testing patterns — Jest

- 100% coverage is required for statements, branches, functions and lines in new or changed code.
- Use `TestBed.createComponent()`; do not use shallow rendering or `NO_ERRORS_SCHEMA`.
- Do not stub templates with `overrideComponent({ set: { template: '' } })`.
- Set signal inputs with `fixture.componentRef.setInput('name', value)` and trigger change detection with `fixture.detectChanges()`.
- Use `jest.fn()`, `jest.spyOn()` and typed mocks.
- Reset all spy call counters and reapply default return values in `beforeEach()`.
- Test one behaviour per `it()` block.
- Name tests `should <behaviour> when <condition>`.
- Verify that a public method or signal exists before writing a test for it.
- Use `provideNoopAnimations()` for PrimeNG components that require animations.

### Standard TestBed setup

```typescript
describe('BookmarkConfigureComponent', () => {
  let component: BookmarkConfigureComponent
  let fixture: ComponentFixture<BookmarkConfigureComponent>

  function initTestComponent(): void {
    fixture = TestBed.createComponent(BookmarkConfigureComponent)
    component = fixture.componentInstance
    fixture.detectChanges()
  }

  beforeEach(waitForAsync(() => {
    TestBed.configureTestingModule({
      imports: [BookmarkConfigureComponent],
      providers: [
        provideHttpClient(),
        provideHttpClientTesting(),
        provideNoopAnimations(),
        providePermissionService(),
        ...provideTranslateTestingService({
          de: require('src/assets/i18n/de.json'),
          en: require('src/assets/i18n/en.json')
        }),
        provideMockStore({ initialState: { bookmark: { configure: initialState } } })
      ]
    }).compileComponents()
  }))

  beforeEach(() => initTestComponent())

  it('should create the component', () => {
    expect(component).toBeTruthy()
  })
})
```

### JSDOM setup

Global browser polyfills belong in `setup-jest.ts`, not in individual spec files:

- `ResizeObserver`
- `matchMedia`
- `postMessage`, if needed
- `BroadcastChannel` via `BroadcastChannelMock`
- `HTMLElement.prototype.ariaLabel`
- OneCX testing helpers such as `ensureIntersectionObserverMockExists()`

Do not repeat browser globals or OneCX test-environment mocks in every spec. One shared setup keeps suites consistent.

## Component harnesses

Use CDK component harnesses for complex components when available. Search for `*.harness.ts` and use `TestbedHarnessEnvironment.harnessForFixture()` before adding direct DOM queries.
