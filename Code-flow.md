After looking at folder structure, let's look at the code flow.

A Dispatcher is medium to communicate with different components of the page -- like the effects and reducers.

- Direction of dispatching an event: 

  A) an event raised by a view (StateFacade) is: aimed at an effect
  B) an event riased by an effect is aimed at reducer
  C) an event raised by a view (StateFacade) is: updating state

This can be outlined as follows.

```    
               (------- A -------)(--------- B ---------)
               -> event -> effect -> event -> reducer -> state
              /
state ->   ui
              \
               -> event -> reducer -> state
               (------------ C -----------)
```

## Flow 1: Rendering article list

The sequence of events that lead to showing list of articles in the homepage:

1. Router mounts `Index.razor` which is a FluxorComponent
1. Runtime calls `OnInitializedAsync` [lifecycle method](https://docs.microsoft.com/en-us/aspnet/core/blazor/components/lifecycle?view=aspnetcore-3.1)
1. `OnInitializedAsync` dispatches two actions:
    1. `StateFacade.GetArticles(limit: 10, offset: 0);` which calls 
        1. `_dispatcher.Dispatch(new GetArticlesAction(...));`
            1. There is only one Effect that handles `GetArticlesAction`: `GetArticlesEffect`
                1. This class fires an HTTP request to `/articles/`. After response is received, depending on the status code either `GetArticlesSuccessAction` or `GetArticlesFailureAction`
                    1. Both these actions are used in reducer `ArticleActionsReducer` with `ReducerMethod` annotation. This makes Fluxor aware of them. Since the output of a reducer is new state, that is used to re-render the control that depends on the state (return type of the reducer).

If this is to be shown in a flow-chart, it could be drawn as follows:

![GetArticles codeflow](images/CodeFlow_GetArticles.png)

Similarly, the sequence of events that lead to showing list of tags in the homepage:

1. Router mounts `Index.razor` which is a FluxorComponent
1. Runtime calls `OnInitializedAsync` [lifecycle method](https://docs.microsoft.com/en-us/aspnet/core/blazor/components/lifecycle?view=aspnetcore-3.1)
1. `OnInitializedAsync` dispatches two actions:
    1. `StateFacade.LoadTags();`
        1. `_dispatcher.Dispatch(new GetTagsAction());`
            1. There is only one Effect that handles `GetTagsAction`: `GetTagsEffect`
                1. This class fires an HTTP request to `/tags/`. After response is received, depending on the status code either `GetTagsSuccessAction` or `GetTagsFailureAction`
                    1. Both these actions are used in reducer `TagActionsReducer` with `ReducerMethod` annotation. This makes Fluxor aware of them. Since the output of a reducer is new state, that is used to re-render the control that depends on the state (return type of the reducer).


Please refer to Fluxor documentation on [Effects](https://github.com/mrpmorris/Fluxor/blob/master/Tutorials/01-BasicConcepts/01B-EffectsTutorial/README.md) for more information.
