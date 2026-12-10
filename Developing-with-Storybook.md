Structure of the project (Code and stories are in the respective widgets directories):

`Widget.tsx` The widget code.   
`WidgetStories.ts` The configuration file for the stories.  
`WidgetStoriesHTML.ts` The HTML widget stories.  
`Widget.stories.tsx` The React widget stories.  
`Widget.useCases.stories.tsx` The React use case stories (optional, see below).  
`index.ts` Exports the widget. When creating a new widget, it needs to be exported in all parent index files.

The story arguments for all widgets are defined in the `src/stories/storyArgs.ts`. 
JSDocs comments in the `src/app/types.ts` are overwritten by these arguments. 
We need this file because HTML stories can't directly access JSDocs comments.

#### Defining new widget property
When defining a new property for a widget, it needs to be added 
- in the widget tsx code as prop, in the Wrapper function at the end of the tsx code file
- in `src/app/types.ts`
- in `dist_plainjs/manually_maintained_types.d.ts`
- in `WidgetStories.ts` 

If the property is a function, the React and HTML Storybook args must be separated (see example below),
because actions are handled differently.
```javascript
export const SearchBarWidgetStoryArgsReact = {
  api: "",
  query: "",
  selectionChangedEvent: action('selectionChangedEvent'),
  parameter: "collection=nfdi4health",
};

export const SearchBarWidgetStoryArgs = {
  api: "",
  query: "",
  selectionChangedEvent: () => {return;},
  parameter: "collection=nfdi4health",
};
```

Hint: For correct execution of the HTML Storybook, build files are needed. 
Do a `npm run build:plainJS` before testing the HTML Storybook.

## Testing the React stories

Stories with a play function are also tests. They run with Vitest in a real browser (Chromium, with Playwright):
- The play function runs after the story is rendered, like a user: it clicks, types and checks the result. The test fails if the story throws an error while rendering, or if a check fails.
- Only stories with a play function are tested. Storybook gives these stories the tag `play-fn` automatically, and `vite.config.mts` only includes this tag (`tags: { include: ["play-fn"] }`).
- Stories without a play function (e.g. state stories like Loading or Error) are not tested. You only see them in Storybook.

### Run the tests
Run these commands from `packages/react`:

| Command | What it does |
|---|---|
| `npm run test:storybook:run` | Runs all stories with a play function once. |
| `npm run test:storybook` | Same, in watch mode (runs again after each change). |
| `npm run test:storybook:run -- src/components/widgets/EntityListWidget` | Runs only the tests of one widget folder. |
| `npm run test:storybook:run -- src/components/widgets/EntityListWidget -t Individuals` | Runs only one story, by its name. |

If Vitest says that the browser is missing, install it once with `npx playwright install chromium`.

You can also see a play function in Storybook: run `npm run storybook`, open the story, and look at the **Interactions** panel. It shows each step and where it failed.

### Where the code goes
- Write the play functions in `WidgetStories.ts` and export them. Connect them in the story with `play:`.
- State stories (stories that differ by the state of the data, e.g. Loading or Error) go in `Widget.stories.tsx`, next to the Default story.
- Use case stories (stories that only differ by their props) go in `Widget.useCases.stories.tsx`, with `tags: ["!autodocs"]` and a title that ends with `/Use Cases`, e.g. `title: "Search/EntityListWidget/Use Cases"`.
- Example: `src/components/widgets/EntityListWidget`.

### Stories that use a real server
If a story loads data from a real server, the test can fail because the server is down or slow, not because of the widget. For these stories, use the server check from `src/stories/serverCheck.ts`. It only works for OLS APIs, and `api` must end with `/`.

```ts
export const Individuals: Story = {
  args: EntityListWidgetIndividualsArgs,
  beforeEach: serverCheckBeforeEach,
  play: withServerCheck(entityListIndividualsPlay),
};
```

Import `serverCheckBeforeEach` and `withServerCheck` from `src/stories/serverCheck.ts`.

- **Before the test:** if the server is down, returns an error, or does not answer in 15 seconds, the test is **skipped**, and the log says why, e.g. `Server was down before the test started: ...`.
- **During the test:** if the play function fails and the server has a problem now, the test fails with a message that blames the server (`A request failed during the test`, `Server too slow` or `Server slow`) and the original error below it. If the server is fine, you see the original error, so it is a real bug.

Timeouts: in a play function, wait for server data at most 15 seconds (`SERVER_TIMEOUT_MS` in `serverCheck.ts`). The whole test has 120 seconds (`testTimeout` in `vite.config.mts`). If a play function waits for the server more often and needs more time, raise `testTimeout`.

### Tips for play functions
- Test behaviour (what happens when the user does something), not appearance. The stories already show the appearance.
- Write one small play function for each feature.
- Find elements like a user does: `getByRole`, `getByLabelText`, `getByText`. No test IDs and no CSS selectors.
- `await` every `userEvent` and `expect`.
- Wait for server data with `findBy...` or `waitFor` and a timeout (e.g. `{ timeout: 15000 }`), never with a fixed delay.
- Data on a server can change, so don't hardcode it (e.g. totals). Read it from the page.
- Break the widget on purpose and check that the test fails. Then undo your change.
- The prompt we use to write play functions with AI is in `src/stories/generate_play_functions.md`.
