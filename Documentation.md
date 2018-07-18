* [Usage](#usage)
  * [Basic](https://stackblitz.com/edit/ionic-select-searchable-basic?file=pages/home/home.html)
  * [Array of objects](https://stackblitz.com/edit/ionic-select-searchable-basic?file=pages/home/home.html)
  * [Array of primitive types](https://stackblitz.com/edit/ionic-select-searchable-primitive-types?file=pages/home/home.html)
  * [Angular Forms - ngModal](https://stackblitz.com/edit/ionic-select-searchable-basic?file=pages/home/home.html)
  * [Angular Forms - FormControl](https://stackblitz.com/edit/ionic-select-searchable-form-control?file=pages/home/home.html)
  * [Inside Ionic Modal page](https://stackblitz.com/edit/ionic-select-searchable-inside-modal?file=pages/home/home.html)
  * [Setting initial value](https://stackblitz.com/edit/ionic-select-searchable-initial-value?file=pages/home/home.html)
  * [Asynchronous search of items](https://stackblitz.com/edit/ionic-select-searchable-on-search?file=pages%2Fhome%2Fhome.html)
  * [Ionic InfiniteScroll](https://stackblitz.com/edit/ionic-select-searchable-infinite-scroll?file=pages%2Fhome%2Fhome.html)
  * [Ionic VirtualScroll](https://stackblitz.com/edit/ionic-select-searchable-virtual-scroll?file=pages%2Fhome%2Fhome.html)
  * [Grouping items](https://stackblitz.com/edit/ionic-select-searchable-groups?file=pages%2Fhome%2Fhome.html)
  * [Grouping items with Ionic VirtualScroll](https://stackblitz.com/edit/ionic-select-searchable-virtual-scroll-groups?file=pages%2Fhome%2Fhome.html)
* [Templates](#templates)
  * [Title template](#title-template)
  * [Item template](#item-template)
  * [Item right template](#item-right-template)
  * [Group template](#group-template)
  * [Group right template](#group-right-template)
  * [Value template](#value-template)
  * [Multiple values template](#multiple-values-template)
  * [Message template](#message-template)
  * [Placeholder template](#placeholder-template)
  * [Displaying multiple values in single line with ellipsis](#displaying-multiple-values-in-single-line-with-ellipsis)
* Validation
  * [Required](https://stackblitz.com/edit/ionic-select-searchable-form-control?file=pages%2Fhome%2Fhome.html)
  * [Min/max selection](https://stackblitz.com/edit/ionic-select-searchable-min-max-validation?file=pages%2Fhome%2Fhome.html)
* [Fields](#fields)
  * [closeButtonText](#closebuttontext)
  * [disabledItems](#disableditems)
  * [focusSearchbar](#focussearchbar)
  * [headerColor](#headercolor)
  * [groupColor](#groupcolor)
  * [groupValueField](#groupvaluefield)
  * [groupTextField](#grouptextfield)
  * [hasInfiniteScroll](#hasinfinitescroll)
  * [hasVirtualScroll](#hasvirtualscroll)
  * [items](#items)
  * [itemsToConfirm](#itemstoconfirm)
  * [isEnabled](#isenabled)
  * [isOkButtonEnabled](#isokbuttonenabled)
  * [isOnSearchEnabled](#isonsearchenabled)
  * [isOpened](#isopened)
  * [itemValueField](#itemvaluefield)
  * [itemTextField](#itemtextfield)
  * [canSearch](#cansearch)
  * [canReset](#canreset)
  * [isMultiple](#ismultiple)
  * [noItemsFoundText](#noitemsfoundtext)
  * [okButtonText](#okbuttontext)
  * [placeholder](#placeholder)
  * [resetButtonText](#resetbuttontext)
  * [searchDebounce](#searchdebounce)
  * [searchPlaceholder](#searchplaceholder)
  * [shouldStoreItemValue](#shouldstoreitemvalue)
  * [virtualScrollApproxItemHeight](#virtualscrollapproxitemheight)
  * [virtualScrollApproxItemWidth](#virtualscrollapproxitemwidth)
  * [virtualScrollBufferRatio](#virtualscrollbufferratio)
  * [virtualScrollHeaderFn](#virtualscrollheaderfn)
* [Methods](#methods)
  * [close()](#close)
  * [disableInfiniteScroll()](#disableinfinitescroll)
  * [enableInfiniteScroll()](#enableinfinitescroll)
  * [endInfiniteScroll()](#endinfinitescroll)
  * [hasValue()](#hasvalue)
  * [open()](#open)
  * [reset()](#reset)
  * [scrollToBottom()](#scrolltobottom)
  * [scrollToTop()](#scrolltotop)
  * [endSearch()](#endsearch)
  * [startSearch()](#startsearch)
* [Events](#events)
  * [onChange](#onchange)
  * [onClose](#onclose)
  * [onInfiniteScroll](#oninfinitescroll)
  * [onOpen](#onopen)
  * [onSearch](#onsearch)
* [Errors](#errors)
  * [SelectSearchable is disabled or already closed](#selectsearchable-is-disabled-or-already-closed)
  * [SelectSearchable is disabled or already opened](#selectsearchable-is-disabled-or-already-opened)
  * [SelectSearchable content cannot be scrolled](#selectsearchable-content-cannot-be-scrolled)

# Templates

## Title template
A template to render title on select page.  
**Note**: If title template is not set, title will be taken from `ion-label`.

### Demo
  * [ionic-select-searchable-title-template](https://stackblitz.com/edit/ionic-select-searchable-title-template?file=pages/home/home.html)

### Example

View:

    <select-searchable>
        <ng-template selectSearchableTitleTemplate>
            Port <span style="color: gray;">(Dry)</span>
        </ng-template>
    </select-searchable>

## Item template
A template to render items.

### Demo
  * [ionic-select-searchable-item-template](https://stackblitz.com/edit/ionic-select-searchable-item-template?file=pages/home/home.html)

### Example

View:

    <select-searchable>
        <ng-template selectSearchableItemTemplate let-port="item">
            {{port.name}} ({{port.country.name}})
        </ng-template>
    </select-searchable>

## Item right template
A template to render the right part of items.

### Demo
  * [ionic-select-searchable-item-right-template](https://stackblitz.com/edit/ionic-select-searchable-item-right-template?file=pages/home/home.html)

### Example

View:

    <select-searchable>
        <ng-template selectSearchableItemRightTemplate let-port="item">
            {{port.country.name}}
        </ng-template>
    </select-searchable>

## Group template
A template to render groups.

### Parameters
**group**
```
{
    value: any,
    text?: any,
    items: any[]
}
```
A group, where `value` is defined by `groupValueField` and `text` is defined by `groupTextField`.

### Demo
  * [ionic-select-searchable-group-template](https://stackblitz.com/edit/ionic-select-searchable-group-template?file=pages/home/home.html)

### Example

View:

    <select-searchable>
        <ng-template selectSearchableGroupTemplate let-group="group">
            {{group.text}} ({{group.items[0].country.flag}})
        </ng-template>
    </select-searchable>

## Group right template
A template to render the right part of groups.

### Parameters
**group**
```
{
    value: any,
    text?: any,
    items: any[]
}
```
A group, where `value` is defined by `groupValueField` and `text` is defined by `groupTextField`.

### Demo
  * [ionic-select-searchable-group-right-template](https://stackblitz.com/edit/ionic-select-searchable-group-right-template?file=pages/home/home.html)

### Example

View:

    <select-searchable>
        <ng-template selectSearchableGroupRightTemplate let-group="group">
            <img class="country-flag" [src]="group.items[0].country.flagUrl" />
        </ng-template>
    </select-searchable>

## Value template
A template to render value.

### Demo
  * [ionic-select-searchable-value-template](https://stackblitz.com/edit/ionic-select-searchable-value-template?file=pages/home/home.html)

### Example

View:

    <select-searchable>
        <ng-template selectSearchableValueTemplate let-port="value">
            {{port.name}} ({{port.country.name}})
        </ng-template>
    </select-searchable>

## Message template
A template to render message.

### Demo
  * [ionic-select-searchable-message-template](https://stackblitz.com/edit/ionic-select-searchable-message-template?file=pages/home/home.html)

### Example

View:

    <select-searchable>
        <ng-template selectSearchableMessageTemplate>
            Select port.
        </ng-template>
    </select-searchable>

## Placeholder template
A template to render placeholder.

### Demo
  * [ionic-select-searchable-placeholder](https://stackblitz.com/edit/ionic-select-searchable-placeholder?file=pages/home/home.html)

### Example

View:

    <select-searchable>
        <ng-template selectSearchablePlaceholderTemplate>
            Port
        </ng-template>
    </select-searchable>

## Multiple values template
A template to render multiple values.

### Demo
  * [ionic-select-searchable-multiple-values-template](https://stackblitz.com/edit/ionic-select-searchable-multiple-values-template?file=pages/home/home.html)

### Example

View:

    <select-searchable
        [isMultiple]="true">
        <ng-template selectSearchableValueTemplate let-ports="value">
            <div class="select-searchable-value-item" *ngFor="let port of ports">
                {{port.name}} ({{port.country.name}})
            </div>
        </ng-template>
    </select-searchable>

## Displaying multiple values in single line with ellipsis

### Demo
  * [ionic-select-searchable-multiple-values-ellipsis-template](https://stackblitz.com/edit/ionic-select-searchable-multiple-values-ellipsis-template?file=pages/home/home.html)

### Example

View:

    <select-searchable
        [isMultiple]="true">
        <ng-template selectSearchableValueTemplate let-ports="value">
            <div class="select-searchable-value-item">
                {{formatPorts(ports)}}
            </div>
        </ng-template>
    </select-searchable>

TypeScript:

    formatPorts(ports: Port[]) {
        return ports.map(port => port.name).join(', ');
    }

# Fields

## closeButtonText
Text for Close button.  
**Note**: The field is only applicable to **iOS** platform, on **Android** only Cross icon is displayed.

### Type
`string`  

### Default value
`'Cancel'`

### Demo
  * [ionic-select-searchable-close-button-text](https://stackblitz.com/edit/ionic-select-searchable-close-button-text?file=pages/home/home.html)

### Example

View:

    <select-searchable
        closeButtonText="Close">
    </select-searchable>

## disabledItems
A list of items to disable.  

### Type
`Array`  

### Default value
`[]`

### Demo
  * [ionic-select-searchable-disabled-items](https://stackblitz.com/edit/ionic-select-searchable-disabled-items?file=pages%2Fhome%2Fhome.html)

### Example

View:

    <select-searchable
        [isMultiple]="true"
        [items]="ports"
        [disabledItems]="disabledPorts">
    </select-searchable>

TypeScript:

    ports: Port[] = [];
    disabledPorts: Port[] = [];

    constructor() {
        this.ports = [
            { id: 1, name: 'Tokai', country: 'Japan' },
            { id: 2, name: 'Vladivostok', country: 'Russia' }
        ];
        this.disabledPorts = [this.ports[0]];
    }

## focusSearchbar
Determines whether searchbar should receive focus when select page is opened.

### Type
`boolean`

### Default value
`false`

### Example

View:

    <select-searchable
        [focusSearchbar]="true">
    </select-searchable>

## groupColor
Group color on select page. [Ionic colors](https://ionicframework.com/docs/theming/theming-your-app/) are supported.

### Type
`string`  

### Default value
`null`

### Example

View:

    <select-searchable
        groupColor="primary">
    </select-searchable>

## groupValueField
Group property to use as a unique identifier to group items, e.g. `country.id`.  
**Note**: `items` should be an object array.

### Type
`string`  

### Default value
`null`

### Demo
  * [ionic-select-searchable-groups](https://stackblitz.com/edit/ionic-select-searchable-groups?file=pages%2Fhome%2Fhome.html)

### Example

View:

    <select-searchable
        groupValueField="country.id">
    </select-searchable>

## groupTextField
Group property to display, e.g. `country.name`.  
**Note**: `items` should be an object array.

### Type
`string`  

### Default value
`null`

### Demo
  * [ionic-select-searchable-groups](https://stackblitz.com/edit/ionic-select-searchable-groups?file=pages%2Fhome%2Fhome.html)

### Example

View:

    <select-searchable
        groupTextField="country.name">
    </select-searchable>

## headerColor
Header color on select page. [Ionic colors](https://ionicframework.com/docs/theming/theming-your-app/) are supported.

### Type
`string`  

### Default value
`null`

### Example

View:

    <select-searchable
        headerColor="primary">
    </select-searchable>

## hasInfiniteScroll
Determines whether Ionic [InfiniteScroll](https://ionicframework.com/docs/api/components/infinite-scroll/InfiniteScroll/) is enabled.  
**Note**: Infinite scroll cannot be used together with virtual scroll.

### Type
`boolean`

### Default value
`false`

### Demo
  * [ionic-select-searchable-infinite-scroll](https://stackblitz.com/edit/ionic-select-searchable-infinite-scroll?file=pages/home/home.html)

### Example
See [onInfiniteScroll](#oninfinitescroll) event.

## hasVirtualScroll
Determines whether Ionic [VirtualScroll](https://ionicframework.com/docs/api/components/virtual-scroll/VirtualScroll/) is enabled.  
**Note**: Virtual scroll cannot be used together with infinite scroll.

### Type
`boolean`

### Default value
`false`

### Demo
  * [ionic-select-searchable-virtual-scroll](https://stackblitz.com/edit/ionic-select-searchable-virtual-scroll?file=pages/home/home.html)

### Example

View:

    <select-searchable
        [hasVirtualScroll]="true">
    </select-searchable>

## items
A list of items.

### Type
`Array`  

### Default value
`[]`

### Example

View:

    <select-searchable
        [items]="ports">
    </select-searchable>

TypeScript:

    ports: Port[] = [];

    constructor() {
        this.ports = [
            { id: 1, name: 'Tokai', country: 'Japan' },
            { id: 2, name: 'Vladivostok', country: 'Russia' }
        ];
    }

## itemsToConfirm
A list of items that are selected and awaiting confirmation by user, when he has clicked OK button.  
After the user has clicked OK button items to confirm are cleared.  
**Note**: `isMultiple` has to be enabled.

### Type
`Array`  

### Default value
`[]`

### Example

View:

    <select-searchable
        #portComponent
        [isMultiple]="true"
        [items]="ports">
    </select-searchable>
    <div>
        Items to confirm: {{portComponent.itemsToConfirm.length}}
    </div>

## isEnabled
Determines whether the component is enabled.

### Type
`boolean`

### Default value
`true`

### Demo
  * [ionic-select-searchable-is-enabled](https://stackblitz.com/edit/ionic-select-searchable-is-enabled?file=pages/home/home.html)

### Example

View:

    <select-searchable
        [isEnabled]="false">
    </select-searchable>

## isOkButtonEnabled
Determines whether OK button is enabled.

### Type
`boolean`

### Default value
`true`

### Example

View:

    <select-searchable
        [isOkButtonEnabled]="false">
    </select-searchable>

## isOnSearchEnabled
Determines whether `onSearch` event is enabled.  

### Type
`boolean`

### Default value
`true`

### Example

View:

    <select-searchable
        [isOnSearchEnabled]="false">
    </select-searchable>

## isOpened
Determines whether the component is opened.

### Type
`boolean`

### Default value
`false`

### Example

TypeScript:

    @ViewChild('portComponent') portComponent: SelectSearchableComponent;

    let isOpened = this.portComponent.isOpened;

## itemValueField
Item property to use as a unique identifier, e.g, `id`.  
**Note**: `items` should be an object array.

### Type
`string`  

### Default value
`null`

### Example

View:

    <select-searchable
        itemValueField="id">
    </select-searchable>

## itemTextField
Item property to display.  
**Note**: `items` should be an object array.

### Type
`string`  

### Default value
`null`

### Example

View:

    <select-searchable
        itemTextField="name">
    </select-searchable>

## canSearch
Determines whether to show Searchbar.

### Type
`boolean`

### Default value
`false`

### Example

View:

    <select-searchable
        [canSearch]="true">
    </select-searchable>

## canReset
Determines whether to show Clear button which clears a value.

### Type
`boolean`

### Default value
`false`

### Demo
  * [ionic-select-searchable-can-reset](https://stackblitz.com/edit/ionic-select-searchable-can-reset?file=pages/home/home.html)

### Example

View:

    <select-searchable
        [canReset]="true">
    </select-searchable>

## isMultiple
Determines whether multiple items can be selected.

### Type
`boolean`

### Default value
`false`

### Demo
  * [ionic-select-searchable-is-multiple](https://stackblitz.com/edit/ionic-select-searchable-is-multiple?file=pages/home/home.html)

### Example

View:

    <select-searchable
        [isMultiple]="true">
    </select-searchable>

## noItemsFoundText
Text to display when no items were found during search.

### Type
`string`  

### Default value
`'No items found.'`

### Example

View:

    <select-searchable
        [noItemsFoundText]="'No ports found.'">
    </select-searchable>

## okButtonText
Text for OK button.

### Type
`string`  

### Default value
`'OK'`

### Example

View:

    <select-searchable
        okButtonText="Select">
    </select-searchable>

## placeholder
A placeholder.

### Type
`string`  

### Default value
`null`

### Demo
  * [ionic-select-searchable-placeholder](https://stackblitz.com/edit/ionic-select-searchable-placeholder?file=pages/home/home.html)

### Example

View:

    <select-searchable
        placeholder="Port">
    </select-searchable>

## resetButtonText
Text for Reset button.

### Type
`string`  

### Default value
`'Clear'`

### Example

View:

    <select-searchable
        resetButtonText="Reset">
    </select-searchable>

## searchDebounce
How long, in milliseconds, to wait to filter items or to trigger `onSearch` event after each keystroke.

### Type
`number`  

### Default value
`250`

### Example

View:

    <select-searchable
        [searchDebounce]="1000">
    </select-searchable>

## searchPlaceholder
A placeholder for Searchbar.

### Type
`string`  

### Default value
`'Search'`

### Example

View:

    <select-searchable
        searchPlaceholder="Enter port name">
    </select-searchable>

## shouldStoreItemValue
Determines whether item value only should be stored in `ngModel`, not the entire item.  
**Note**: Item value is defined by `itemValueField`.

### Type
`boolean`

### Default value
`false`

### Demo
  * [ionic-select-searchable-should-store-item-value](https://stackblitz.com/edit/ionic-select-searchable-should-store-item-value?file=pages%2Fhome%2Fhome.html)

### Example

View:

    <select-searchable
        [shouldStoreItemValue]="true">
    </select-searchable>


## virtualScrollApproxItemHeight

See Ionic VirtualScroll [approxItemHeight](https://ionicframework.com/docs/api/components/virtual-scroll/VirtualScroll/).

### Type
`string`  

### Default value
`'40px'`

### Example

View:

    <select-searchable
        virtualScrollApproxItemHeight="100px">
    </select-searchable>

## virtualScrollApproxItemWidth

See Ionic VirtualScroll [approxItemWidth](https://ionicframework.com/docs/api/components/virtual-scroll/VirtualScroll/).

### Type
`string`  

### Default value
`'100%'`

### Example

View:

    <select-searchable
        virtualScrollApproxItemWidth="100%">
    </select-searchable>

## virtualScrollBufferRatio

See Ionic VirtualScroll [bufferRatio](https://ionicframework.com/docs/api/components/virtual-scroll/VirtualScroll/).

### Type
`number`  

### Default value
`3`

### Example

View:

    <select-searchable
        [virtualScrollBufferRatio]="5">
    </select-searchable>

## virtualScrollHeaderFn

See Ionic VirtualScroll [bufferRatio](https://ionicframework.com/docs/api/components/virtual-scroll/VirtualScroll/).

### Type
`Function`  

### Default value
`null`

### Demo
  * [ionic-select-searchable-virtual-scroll-groups](https://stackblitz.com/edit/ionic-select-searchable-virtual-scroll-groups?file=pages%2Fhome%2Fhome.html)

### Example

View:

    <select-searchable
        [virtualScrollHeaderFn]="getGroupText">
    </select-searchable>

TypeScript:

    getGroupText(port: Port, portIndex: number, ports: Port[]) {
        if (portIndex === 0 || port.country.id !== ports[portIndex - 1].country.id) {
            return port.country.name;
        }

        return null;
    }

# Methods

## close()
Closes select page.

### Returns
`Promise<any>`  
Promise that resolves after select page has been closed.

### Example

View:

    <select-searchable
        #portComponent>
    </select-searchable>

TypeScript:

    @ViewChild('portComponent') portComponent: SelectSearchableComponent;

    close() {
        this.portComponent.close();
    }

## disableInfiniteScroll()
Disables infinite scroll.

### Demo
  * [ionic-select-searchable-infinite-scroll](https://stackblitz.com/edit/ionic-select-searchable-infinite-scroll?file=pages%2Fhome%2Fhome.html)

### Example

View:

    <select-searchable
        #portComponent>
    </select-searchable>

TypeScript:

    @ViewChild('portComponent') portComponent: SelectSearchableComponent;

    close() {
        this.portComponent.disableInfiniteScroll();
    }

## enableInfiniteScroll()
Enables infinite scroll.

### Demo
  * [ionic-select-searchable-infinite-scroll](https://stackblitz.com/edit/ionic-select-searchable-infinite-scroll?file=pages%2Fhome%2Fhome.html)

### Example

View:

    <select-searchable
        #portComponent>
    </select-searchable>

TypeScript:

    @ViewChild('portComponent') portComponent: SelectSearchableComponent;

    close() {
        this.portComponent.enableInfiniteScroll();
    }

## endInfiniteScroll()
Ends infinite scroll.

### Demo
  * [ionic-select-searchable-infinite-scroll](https://stackblitz.com/edit/ionic-select-searchable-infinite-scroll?file=pages%2Fhome%2Fhome.html)

### Example

View:

    <select-searchable
        #portComponent>
    </select-searchable>

TypeScript:

    @ViewChild('portComponent') portComponent: SelectSearchableComponent;

    close() {
        this.portComponent.endInfiniteScroll();
    }

## hasValue()
Determines whether any item has been selected.

### Returns
`boolean`

### Example

View:

    <select-searchable
        #portComponent>
    </select-searchable>

TypeScript:

    @ViewChild('portComponent') portComponent: SelectSearchableComponent;

    hasValue() {
        this.portComponent.hasValue();
    }

## open()
Opens select page.

### Returns
`Promise<any>`  
Promise that resolves after select page has been opened.

### Example

View:

    <select-searchable
        #portComponent>
    </select-searchable>

TypeScript:

    @ViewChild('portComponent') portComponent: SelectSearchableComponent;

    open() {
        this.portComponent.open();
    }

## reset()
Resets value.

### Example

View:

    <select-searchable
        #portComponent>
    </select-searchable>

TypeScript:

    @ViewChild('portComponent') portComponent: SelectSearchableComponent;

    reset() {
        this.portComponent.reset();
    }

## scrollToBottom()
Scrolls to the bottom of select page content.

### Returns
`Promise<any>`  
Promise that resolves after scroll has been completed.

### Example

View:

    <select-searchable
        #portComponent>
    </select-searchable>

TypeScript:

    @ViewChild('portComponent') portComponent: SelectSearchableComponent;

    scrollToBottom() {
        this.portComponent.scrollToBottom();
    }

## scrollToTop()
Scrolls to the top of select page content.

### Returns
`Promise<any>`  
Promise that resolves after scroll has been completed.

### Demo
  * [ionic-select-searchable-scroll-to-top](https://stackblitz.com/edit/ionic-select-searchable-scroll-to-top?file=pages/home/home.html)

### Example

View:

    <select-searchable
        #portComponent>
    </select-searchable>

TypeScript:

    @ViewChild('portComponent') portComponent: SelectSearchableComponent;

    scrollToTop() {
        this.portComponent.scrollToTop();
    }

## endSearch()
Ends search process by hiding loading spinner and refreshing items.  
Use it together with `onSearch` event to indicate search end.

### Demo
  * [ionic-select-searchable-on-search](https://stackblitz.com/edit/ionic-select-searchable-on-search?file=pages%2Fhome%2Fhome.html)

### Example

View:

    <select-searchable
        (onSearch)="searchPorts($event)">
    </select-searchable>

TypeScript:

    searchPorts(event: {
        component: SelectSearchableComponent,
        text: string
    }) {
        event.component.startSearch();

        // Get ports from a storage and stop searching.
        event.component.endSearch();
    }

## startSearch()
Starts search process by showing loading spinner.  
Use it together with `onSearch` event to indicate search start.

### Demo
  * [ionic-select-searchable-on-search](https://stackblitz.com/edit/ionic-select-searchable-on-search?file=pages%2Fhome%2Fhome.html)

### Example

View:

    <select-searchable
        (onSearch)="searchPorts($event)">
    </select-searchable>

TypeScript:

    searchPorts(event: {
        component: SelectSearchableComponent,
        text: string
    }) {
        event.component.startSearch();

        // Get ports from a storage and stop searching.
        event.component.endSearch();
    }

# Events

## onChange
Fires when the user has selected item/s.

### Parameters
**event**
```
{
    component: SelectSearchableComponent,
    value: any
}
```
An object containing a reference to the component and a selected value.

### Example

View:

    <select-searchable
        (onChange)="portChange($event)">
    </select-searchable>

TypeScript:

    portChange(event: {
        component: SelectSearchableComponent,
        value: any
    }) {
        let port = event.value;
    }

## onClose
Fires when the user has closed select page.

### Parameters
**event**
```
{
    component: SelectSearchableComponent
}
```
An object containing a reference to the component.

### Example

View:

    <select-searchable
        (onClose)="onClose($event)">
    </select-searchable>

TypeScript:

    onClose(event: { component: SelectSearchableComponent }) {

    }

## onInfiniteScroll
Fires when the user has scrolled to the end of the list.  
**Note**: `hasInfiniteScroll` has to be enabled.

### Parameters
**event**
```
{
    component: SelectSearchableComponent,
    infiniteScroll: InfiniteScroll,
    text: string
}
```
An object containing a reference to the component and infinite scroll.

### Demo
  * [ionic-select-searchable-infinite-scroll](https://stackblitz.com/edit/ionic-select-searchable-infinite-scroll?file=pages/home/home.html)

### Example

View:

    <select-searchable
        [items]="ports"
        [hasInfiniteScroll]="true"
        (onInfiniteScroll)="getMorePorts($event)">
    </select-searchable>

TypeScript:

    currentPage = 1;
    ports: Port[] = [];

    constructor() {
        // Display the first page of ports.
        this.ports = this.portsDb(1);
    }

    portsDb(page: number = 1, size: number = 15): Port[] {
        let ports = [
            { id: 1, name: 'Tokai', country: 'Japan' },
            { id: 2, name: 'Vladivostok', country: 'Russia' },
            { id: 3, name: 'Navlakhi', country: 'India' },
            { id: 4, name: 'Cayman Brac', country: 'Cayman Islands' },
            // More ports here.
            ...
            { id: 45, name: "Santa Eugenia De Riveira", country: 'Spain' }
        ];

        // Paginate ports.
        return ports.slice((page - 1) * size, ((page - 1) * size) + size);
    }
    
    getPorts(page: number = 1, size: number = 15): Observable<Port[]> {
        return new Observable<Port[]>(observer => {
            observer.next(this.portsDb(page, size));
            observer.complete();
        }).pipe(delay(2000));
    }

    getMorePorts(event: {
        component: SelectSearchableComponent,
        infiniteScroll: InfiniteScroll,
        text: string
    }) {
        // There're no more ports - disable infinite scroll.
        if (this.currentPage > 3) {
            event.infiniteScroll.enable(false);
            return;
        }

        this.getPorts(this.currentPage).subscribe(ports => {
            event.component.items = event.component.items.concat(ports);
            event.infiniteScroll.complete();
            this.currentPage++;
        });
    }

## onOpen
Fires when the user has opened select page.

### Parameters
**event**
```
{
    component: SelectSearchableComponent
}
```
An object containing a reference to the component.

### Example

View:

    <select-searchable
        (onOpen)="onOpen($event)">
    </select-searchable>

TypeScript:

    onOpen(event: { component: SelectSearchableComponent }) {

    }

## onSearch
Fires when the user is typing in Searchbar.  
**Note**: `canSearch` and `isOnSearchEnabled` has to be enabled.

### Parameters
**event**
```
{
    component: SelectSearchableComponent,
    infiniteScroll: InfiniteScroll,
    text: string
}
```
An object containing a reference to the component and typed text.

### Demo
  * [ionic-select-searchable-on-search](https://stackblitz.com/edit/ionic-select-searchable-on-search?file=pages%2Fhome%2Fhome.html)

### Example

View:

    <select-searchable
        (onSearch)="searchPorts($event)">
    </select-searchable>

TypeScript:

    searchPorts(event: {
        component: SelectSearchableComponent,
        text: string
    }) {
        event.component.startSearch();

        // Get ports from a storage and stop searching.
        event.component.endSearch();
    }

# Errors

## SelectSearchable is disabled or already closed
```
ERROR Error: Uncaught (in promise): SelectSearchable is disabled or already closed.
```

The error occurs when `close()` method is invoked while component is disabled or closed.  
**Note**: Ionic will only throw the error in development mode when running application with `ionic serve`.

### Solution
The error can be ignored as it will not happen in production mode. However, you can still prevent it by using `catch`
```
this.portComponent.close().catch(() => { });
```

or by checking `isEnabled` and `isOpened` fields.
```
if (this.portComponent.isEnabled && this.portComponent.isOpened) {
    this.portComponent.close();
}
```

## SelectSearchable is disabled or already opened
```
ERROR Error: Uncaught (in promise): SelectSearchable is disabled or already opened.
```

The error occurs when `open()` method is invoked while component is disabled or opened.  
**Note**: Ionic will only throw the error in development mode when running application with `ionic serve`.

### Solution
The error can be ignored as it will not happen in production mode. However, you can still prevent it by using`catch`
```
this.portComponent.open().catch(() => { });
```

or by checking `isEnabled` and `isOpened` fields.
```
if (this.portComponent.isEnabled && !this.portComponent.isOpened) {
    this.portComponent.open();
}
```

## SelectSearchable content cannot be scrolled
```
ERROR Error: Uncaught (in promise): SelectSearchable content cannot be scrolled.
```

The error occurs when `scrollToTop()` or `scrollToBottom()` method is invoked while component is not opened.  
**Note**: Ionic will only throw the error in development mode when running application with `ionic serve`.

### Solution
The error can be ignored as it will not happen in production mode. However, you can still prevent it by adding `catch`
```
this.portComponent.scrollToTop().catch(() => { });
```

or by checking `isOpened` field.
```
if (this.portComponent.isOpened) {
    this.portComponent.scrollToTop();
}
```