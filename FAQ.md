## 1. Why do I get error `Can't bind to 'items' since it isn't a known property of 'select-searchable'`?

The error occurs when `SelectSearchableModule` isn't imported to your app module. In case of using lazy loading you need to import `SelectSearchableModule` to every page module.

```
import { LazyPage } from './lazy';
import { SelectSearchableModule } from 'ionic-select-searchable';

@NgModule({
    declarations: [
        LazyPage
    ],
    imports: [
        IonicPageModule.forChild(LazyPage),
        SelectSearchableModule
    ]
})
export class LazyPageModule { }
```

## 2. What's the best way to handle a large amount of items? 
Loading time and responsiveness of the component might get rather slow, when dealing with a lot of items, e.g. a 1000 or more.
There are two ways to tackle it.

**Async search**
 
In this case no items are loaded and displayed initially. Items will be added while user is typing to search.  
See [demo](https://stackblitz.com/edit/ionic-select-searchable-on-search).
 
**Infinite scroll**

This approach relies on Ionic [InfiniteScroll](https://ionicframework.com/docs/api/components/infinite-scroll/InfiniteScroll/).  
Initially only the first bunch of items is loaded and displayed, for example we can show only the first 20 items.  
Then more items is loaded bunch by bunch while user is scrolling down.  
See [demo](https://stackblitz.com/edit/ionic-select-searchable-infinite-scroll).
 
**Virtual scroll**

This approach relies on Ionic [VirtualScroll](https://ionicframework.com/docs/api/components/virtual-scroll/VirtualScroll/).  
See [demo](https://stackblitz.com/edit/ionic-select-searchable-virtual-scroll).

## 3. Why I can only see label but the component does not appear/render?
Since [2.7.0](../releases/tag/2.7.0) `<select-searchable>` requires Ionic `item-content` attribute to work.
```
<select-searchable item-content>
</select-searchable>
```

