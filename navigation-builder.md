# Navigation Builder

**WARNING: THIS DOCUMENT IS STILL UNDER CONSTRUCTION** 

**PLEASE WAIT UNTIL THIS WARNING HAS BEEN REMOVED TO TRY TO FOLLOW ANY STEPS PROVIDED**


The navigation builder allows you to define your overall routes for your application. Although the navigation builder allows you to create hierarchical menus, it will always be flattened out when in order to define a set of routes that correspond to all screens in a given navigation.

![Template Builder](images/navigation-builder.png)

Let's first go over all of the components of the navigation builder. The navigation builder has the following properties:

![Template Builder](images/navigation-builder-properties.png)

- Name - this is the name of the navigation. If you plan on exporting an application using the navigation builder, then this is going to be the name of the .zip file downloaded
- Description - this is the description of the navigation
- Title - this is the title used in the `configureRouter` function to set the title of the application
- Shell - this allows you to pick a top level container. Typically, this is a screen that container a `router-view` custom element
- Routes - this hierarchy allows you to define routes as well as labels so that you can use this for you main menu as well as defining all of the routes in the `configureRouter` function

You have the following actions that you can perform on a navigation:

- Export - after you have all of your screens ready and a navigation with corresponding routes, you can export the application to your local file system. Please refer to the [ Application Export ](application-export) document for guidance on running your application locally
- New - this allows you to create a new navigation. The mnemonic to execute this button is `Ctrl|Cmd + Plus`
- Save - this allows you to save your current navigation. The mnemonic to execute this button is `Ctrl|Cmd + S`
- Load - this allows you to load an existing navigation
- Delete - this allow you to delete an existing navigation
- Add new route - this allows you to add a new route at the level where the button is clicked
- Delete route - this allows you to remove a route and all children at the level where the button is clicked

Let's now take a look at the fields that make up an individual route: 

![Template Builder](images/navigation-builder-routes.png)

- IsNav - this is a checkbox that determines if the route should be visible when creating a menu from the router
- IsDefault - this indicates which of the routes is identified as the default route. **Note:** currently, you can check all routes with this value. Only one route should ever have this selected
- Screen - this is a dropdown that lists all of your screens across all projects. You may have projects where you have created screens or dialogs that are common across all applications
- Display - this is what is display in the menu
- Icon - this is an icon that can be used for display in the menu or the screen. This defaults to the icon selected when creating the screen
- Route - this is the route for the router. It defaults to the name of the screen
- Href - this is the href for the router. It may not be necessary. It defaults to the name of the screen

As you can see from the screenshot above, we have a hierarchical menu representation that we want our application to use. You will also notice that we have a `Contacts` route entry that is not a screen but a parent to children. In this way, the `Contacts` entry is ignored in the router but is present in the menu. 

You will also notice that we have an entry that is not included with the IsNav checkbox. This is due to the fact that the menu screen is not a route. We include it here so that when we export it is included as the list of screens to include.

## Contact Manager - Quick Start
Okay, let's take a stab of creating our own application. The following is a screenshot of the final product that we are going to build:

**TBD**

### Styles

We are going to need to create a single styles sheet so that we can reference it from our screens:

1. Navigate to the Styles screen and create a new style and call it `contact-manager-style`
2. In the Styles editor, add the following CSS:
  ```css
  :root {
    --page-bg-color: #f3f3f4;
    --page-color: #676a6c;
    --page-card-font-family: open sans,Helvetica Neue,Helvetica,Arial,sans-serif;
    --page-card-border-color: #e7eaec;
    --page-header-button-color: #a7b1c2;
    --white-bg-color: #fff;
    --menu-bg-color: #2f4050;
    --menu-active-bg-color: #293846;
    --menu-active-border-color: #63ccf5;
    --menu-item-color: #a7b1c2;
    --menu-item-active-color: #fff;
    --wizard-header-active-bg-color: #0369b1;
    --wizard-header-active-color: #333;
    --wizard-header-bg-color: #f3f3f4;
    --wizard-header-color: #a7b1c2;
    --wizard-header-hover-bg-color: #00439b;
    --wizard-progress-bar-bg-color: #0369b1;
  }

  html, body, .page-host {
    height: 100%;
    margin: 0;
  }

  .background-black { background-color: black; }
  .background-lightgray { background-color: lightgray; }
  .left-pane { 
    background-color: black; 
    color: white;
  }
  .badge-lg {
    height: 45px;
    width: 45px;
    padding: 15px 20px;
    border-radius: 50px !important;
    font-size: 16px;  
  }

  .cm-loader-container {
    position: absolute;
    top: 0;
    left: 0;
    height: 100%;
    width: 100%;
    background-color: rgba(169,169, 169, .3);
    z-index: 200;
  }
  .cm-loader {
    position: absolute;
    top: calc(50% - 68px);
    left: calc(50% - 68px);
    border: 16px solid #f3f3f3; 
    border-top: 16px solid #63ccf5; /*#3498db;*/ /* Blue */
    border-radius: 50%;
    width: 120px;
    height: 120px;
    animation: spin 2s linear infinite;
  }

  @keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
  }

  .cm-page {
    font-family: var(--page-card-font-family);
    font-size: 13px;
    background-color: var(--page-bg-color);
    color: var(--page-color);
  }
  .cm-page-header {
    min-height: 50px;
    background-color: var(--white-bg-color);
    color: var(--page-color);
  }
  .cm-page-header button:not(.btn-primary) {
    color: var(--page-header-button-color);
  }
  .cm-page-header button:last-child {
    margin-right: 40px;
  }
  .cm-page-content {
    background-color: var(--white-bg-color);
    color: var(--page-color);
    padding: 15px;
    margin: 20px;
  }
  .cm-page-card {
    font-family: var(--page-card-font-family);
    background-color: var(--white-bg-color);
    color: var(--page-color);
    border-color: var(--page-card-border-color);
    border-style: solid solid none;
    border-width: 1px 0;
  }
  .cm-page-card h2 {
    font-family: var(--page-card-font-family);
    font-weight: 100;
    font-size: 24px;
    color: var(--page-color);
    line-height: 1.1;  
  }
  .cm-page-card input {
    font-size: 14px;
  }
  .cm-page-card-title {
    border-bottom: 1px solid var(--page-card-border-color);
  }
  .cm-page-card-title h5 {
    padding: 15px;
    font-size: 14px;
    font-weight: 600;
    text-overflow: ellipsis;
  }
  .cm-page-card-content {
    padding: 15px 20px 20px 20px;
  }
  .cm-menu-background {
    background-color: var(--menu-bg-color);
  }
  .cm-menu-logo {
    padding: 10px 0;
    z-index: 1;
  }
  .cm-menu-logo img {
    height:48px;
    width:50%;
    margin-left:25%;
    margin-right:25%;
    display:block;
  }
  .cm-menu-logo .logo-element {
    text-align: center;
    font-size: 16px;
    font-weight: 600;
    color: var(--menu-item-active-color);
    padding: 18px 0;
  }
  .cm-menu {
    margin:0;
    padding:0;
    background-color: var(--menu-bg-color);
    padding-left: 15px;
  }
  .cm-menu-item {
    border-left: 4px solid transparent;
    color: var(--menu-item-color);
  }
  .cm-menu-item a,
  .cm-menu-item label {
    padding: 7px 15px;
    display: block;
    text-decoration: none;
    font-weight: 600;
  }
  .cm-menu-item a {
    color: var(--menu-item-color);
  }
  .cm-menu-item:hover,
  .cm-menu-item:hover>a,
  .cm-menu-item:hover>div>a,
  .cm-menu-item:hover>div>label {
    background: var(--menu-active-bg-color);
    color: var(--menu-item-active-color);
  }
  .cm-menu > .parent-active {
    border-left: 4px solid var(--menu-active-border-color);
    background: var(--menu-active-bg-color);
  }
  .cm-menu .item-active,
  .cm-menu .item-active > a,
  .cm-menu .item-active > label {
    color: var(--menu-item-active-color);
  }
  .cm-menu .item-active,
  .cm-menu .item-active * {
    background: var(--menu-active-bg-color);
  }

  .count-info .label {
    line-height: 12px;
    padding: 2px 5px;
    position: absolute;
    right: 3px;
    top: 6px;
    font-weight: 600;
    font-size: 10px;
  }
  .label-primary {
    background-color: #ec721e;
    color: var(--white-bg-color);
  }
  .cm-sidebar-narrow .menu-title {
    font-size: 16px;
  }
  .cm-sidebar-narrow .cm-menu-item {
    position: initial;
  }
  .cm-sidebar-narrow .cm-sub-menu {
    position: absolute;
    top: 120px;
    left: 80px;
    z-index: 99999;
  }
  .cm-sidebar-narrow .cm-menu>li>a>span,
  .cm-sidebar-narrow .cm-menu>li>div>label>div>span,
  .cm-sidebar-narrow .cm-menu>li>div>label>div>.cm-menu-caret {
    display: none;
  }
  .cm-sidebar-narrow .cm-sub-menu {
    min-width: 240px;
  }
  .cm-sidebar-narrow ol.tree li input:not(:checked) {
    display: none;
  }
  .cm-sidebar-narrow .cm-sub-menu>li>a:active .cm-sidebar-narrow .cm-sub-menu {
    display: none;
  }
  .dropdown-alerts {
    margin-left: -123px;
    width: 310px;
    min-width: 0;
    padding: 10px;
  }
  .link-block {
    font-size: 12px;
    padding: 10px;
  }
  .nav.navbar-top-links .link-block a {
    font-size: 12px;
  }
  .link-block a {
    color: inherit;
  }

  /* animate page transitions */
  .au-enter-active {
    -webkit-animation: fadeInRight 1s;
    animation: fadeInRight 1s;
  }

  /* animation definitions */
  @-webkit-keyframes fadeInRight {
    0% {
      opacity: 0;
      -webkit-transform: translate3d(100%, 0, 0);
      transform: translate3d(100%, 0, 0)
    }
    100% {
      opacity: 1;
      -webkit-transform: none;
      transform: none
    }
  }

  @keyframes fadeInRight {
    0% {
      opacity: 0;
      -webkit-transform: translate3d(100%, 0, 0);
      -ms-transform: translate3d(100%, 0, 0);
      transform: translate3d(100%, 0, 0)
    }
    100% {
      opacity: 1;
      -webkit-transform: none;
      -ms-transform: none;
      transform: none
    }
  }
  ```
  You will notice that we are using some CSS3 variables. They should be support in all browsers.

Now, let's move on and create our screens. We are going to prefix all of our screens just to be sure that we don't have a naming collision with the default HTML elements.

From the navigation screenshot above, we are going to need to create five (5) screens:

- shell - this will be our shell for the application. It will contain the custom element `router-view`
- home - this is our home screen
- contacts - this will display a list of contacts in a table
- contact - this will allow us to edit an individual contact
- menu - this will be the application menu and will live in the shell


**NOTE: NEED TO CREATE MENU FIRST**

### Shell screen

1. Create a new screen and call it `cm-shell`
2. In the settings tab, make sure that you include the `contact-manager-styles` under the Screen Styles field
3. Also, make sure that you include `cm-menu` under the Custom Elements field
4. In the designer, add the following HTML:
  ```html
  <div class="drag-container drag-item flex-row full-height">
    <require from="cm-menu"></require>

    <sidebar class="flex-column-1 min-max-width-300 align-items-center justify-content-center">
      <cm-menu class="flex-column-1"></cm-menu>
    </sidebar>
    <main class="drag-container drag-item flex-column-1 align-items-center justify-content-center">
      <router-view swap-order="after" class="flex-column-1"></router-view>
    </main>
  </div>
  ```
  As you can see from above, we have a simple shell that has two columns. It also contains a reference to our `cm-menu` screen as a custom element. Finally, we also are referencing the `router-view` Aurelia custom element. Here is how the designer should appear:

  ![Template Builder](images/navigation-builder-shell.png)

5. Save your screen

### Home screen

1. Create another screen and call it, `cm-home`
2. In the designer, add the following HTML:
  ```html
  <section class="cm-page-content au-animate drag-container drag-item">
    <h2 class="drag-container drag-item">
      Welcome to the Contact Manager!
    </h2>
  </section>
  ```
  Here is how the designer should appear:

  ![Template Builder](images/navigation-builder-home.png)

3. Save your screen

### Contacts screen

1. Create another screen and call it, `cm-contacts`
2. In the designer use the Entities tab and select the Contact entity. Check the fields as shown below as well as pick `Table Edit` from the dropdown and drag onto the designer

  ![Template Builder](images/navigation-builder-contacts-entity.png)

  Here is how the designer should appear:

  ![Template Builder](images/navigation-builder-contacts.png)

3. You will want to modify the HTML slightly by wrapping existing markup as follows:
  ```html
  <section class="cm-page-content au-animate drag-container drag-item">
    <form class="drag-container drag-item"> 
      <table class="table-condensed table"> 
        <thead class="table-header-red"> 
          <tr>  
            <th class="">First Name
            </th> 
            <th>Last Name
            </th> 
            <th>Gender
            </th> 
          </tr> 
        </thead> 
        <tbody> 
          <tr repeat.for="row of data" with.bind="row">  
            <td class=""> 
              <input type="text" id="firstName" class="form-control" value.bind="firstName"> 
            </td> 
            <td> 
              <input type="text" id="lastName" class="form-control" value.bind="lastName"> 
            </td> 
            <td> 
              <label for="${opt}" repeat.for="opt of genderList" class="margin-left-5 margin-right-10"> 
                <input type="radio" id="${opt}" name="genderGroup${row.id}" model.bind="opt" checked.bind="gender">
     ${opt} 
              </label> 
            </td> 
          </tr> 
        </tbody> 
      </table> 
    </form>
  </section>
  ```
4. By wrapping the markup, we are able to automatically enlist into Aurelia's CSS animation
5. Save your screen

### Contact screen

1. Create another screen and call it, `cm-contact`
2. In the designer, use the Entities tab and select Contact Entity. Check the fields as shown below as well as pick `Form Edit` from the dropdown and drag onto the designer

  Here is how the designer should appear:

  ![Template Builder](images/navigation-builder-contact.png)

3. You will want to modify the HTML slightly by wrapping existing markup as follows:
  ```html
  <section class="cm-page-content au-animate drag-container drag-item">
    <form class="drag-container drag-item">  
      <div class="form-group"> 
        <label for="firstName">First Name
        </label> 
        <input type="text" id="firstName" class="form-control" value.bind="currentItem.firstName"> 
      </div> 
      <div class="form-group"> 
        <label for="lastName">Last Name
        </label> 
        <input type="text" id="lastName" class="form-control" value.bind="currentItem.lastName"> 
      </div> 
      <div class="form-group"> 
        <h5>Gender
        </h5> 
        <label for="${opt}" repeat.for="opt of genderList" class="margin-left-5 margin-right-10"> 
          <input type="radio" id="${opt}" name="genderGroup" value.bind="opt" checked.bind="currentItem.gender">
     ${opt} 
        </label> 
      </div> 
    </form>
  </section>
  ```
4. By wrapping the markup, we are able to automatically enlist into Aurelia's CSS animation
5. Save your screen

### Menu screen

1. Create another screen and call it, `cm-menu`
2. In the designer, add the following HTML:
  ```html
  <ol class="cm-menu tree flex-column-1 drag-container drag-item">
    <li repeat.for="item of navigation" title="${item.display}" class="cm-menu-item">
      <a if.bind="item.routes.length == 0" href.bind="item.href" class="user-select-none">
        <i if.bind="item.icon" class="fa fa-${item.icon} fa-2x margin-right-10 pointer-events-none"></i>
        <span class="pointer-events-none">${item.display}</span>
      </a>
      <div if.bind="item.routes.length > 0" class="">
        <label for="${item.id}" class="cm-menu-label user-select-none">
          <div class="flex-row-1">
            <i class="flex-row-none fa fa-${item.icon} fa-2x margin-right-10 pointer-events-none"></i>
            <span class="flex-row-1 pointer-events-none">${item.display}</span>
            <i class="cm-menu-caret fa ${inputCheck.checked ? 'fa-angle-down' : 'fa-angle-left'} pointer-events-none"></i>
          </div>
        </label>
        <input ref="inputCheck" type="checkbox" id="${item.id}" class="cm-menu-parent pointer-events-none">
        <ol class="cm-sub-menu flex-column-1">
          <li show.bind="sub.nav" class="cm-menu-item field user-select-none" repeat.for="sub of item.routes">
            <a href.bind="sub.href" class="user-select-none" click.delegate="actions.handleSubmenuClick($event)">
              <i if.bind="sub.icon" class="fa fa-${sub.icon} fa-lg margin-right-10 pointer-events-none"></i>
              <span class="pointer-events-none">${sub.display}</span>
            </a>
          </li>
        </ol>
      </div>
    </li>
  </ol>
  ```
  Here is how the designer should appear:

  ![Template Builder](images/navigation-builder-menu.png)

  As you can see, you really cannot see much from the designer perspective as the menu is really data-driven.

3. In the actions tab, add the following JavaScript:
  ```javascript
  function (that, V) {
    
    function attached() {
      that.cmMenu = document.querySelector(".cm-menu");
      that.cmMenu.addEventListener("click", that.actions.activateLink.bind(that));
    }
    
    function detached() {
      that.cmMenu.removeEventListener("click", that.actions.activateLink.bind(that));
    }
    
    function activateLink(e) {
      if (e.target.nodeName === "OL") return;
      let cls = that.cmMenu.querySelectorAll(".item-active, .parent-active");
      if (cls) {
        cls.forEach(item => {
          item.classList.remove("item-active");
          item.classList.remove("parent-active");
        });
      }
      if (e.target.nodeName === "INPUT") {
        e.target.parentElement.classList.add("item-active");
      } else {
        e.target.classList.add("item-active");
      }

      let parent = that.actions.findChildWithParentClass(e.target, "cm-menu");
      if (parent) {
        parent.classList.add("parent-active");
      }
      return true;
    }
    
    function findChildWithParentClass(target, cls) {
      let node = target;
      while (node.parentElement != null) {
        if (node.parentElement.classList.contains(cls)) return node;
        node = node.parentElement;
      }
      return null;
    }
    
    function handleSubmenuClick(e) {
      let sb = document.querySelector("#sidebar-tab");
      let target = e.target;
      let inputParent = target.parentElement.parentElement.parentElement;
      let ipt = inputParent.querySelector("input");
      if (ipt && sb) {
        if (sb.classList.contains("cm-sidebar-narrow")) {
          ipt.checked = !ipt.checked;
        }
      }
      return true;
    }
    
    return {
      attached: attached,
      activateLink: activateLink,
      findChildWithParentClass: findChildWithParentClass,
      handleSubmenuClick: handleSubmenuClick
    };
  }
  ```
4. In the settings tab, make sure that you include `contact-manager` under the Navigation field. It uses the navigation object to create the menu dynamically
5. Save your screen


[ <- Previous ](entity-builder) | [ Home ](home) | [ Next -> ](application-export)
