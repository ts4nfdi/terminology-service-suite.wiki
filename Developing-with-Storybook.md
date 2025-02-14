Structure of the project (Code and stories are in the respective widgets directories):

`Widget.tsx` The widget code.   
`WidgetStories.ts` The configuration file for the stories.  
`WidgetStoriesHTML.ts` The HTML widget stories.  
`Widget.stories.tsx` The React widget stories.  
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