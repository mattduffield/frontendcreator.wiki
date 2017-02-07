#Tutorial - Container with collapsible Panes, Part 1

The following are the steps required to use **FrontEnd Creator** to create a dock container using Flexbox. This is part 1 in a three-part series. We will create a dock container in this first tutorial. The container will have two collapsible panes. Here is a screen shot of the layout we are going to build:

![Tutorial Project](../wiki/images/tutorials/tutorial-container.png)


Let's get started.

1. Start by creating a project called, `Tutorial Project`. Add any description and left the rest of the properties with their default values. Your screen should look like the following:

  ![Tutorial Project](../wiki/images/tutorials/tutorial-project.png)

2. Once you click save, you will go to the Project Dashboard. We will go straight to the screens.

  ![Tutorial Project Dashboard](../wiki/images/tutorials/tutorial-project-dashboard.png)

3. Click on the plus button to add a new screen.

  ![Tutorial Container Properties](../wiki/images/tutorials/tutorial-container-properties.png)

4. Now we are ready to start building our layout. There are a total of five elements that we will use. We will create each individually using an animation that you can follow along.

  ![Tutorial Container Animation](../wiki/images/tutorials/tutorial-form-screen.gif)

  Here is a recap of each of the elements that were added and settings. In each element we set specific classes and styles. The following is a breakdown for each element:

  Element | Host | Class | Style
  --- | --- | --- |---
  DIV |  | flex-column full-height | 
  HEADER | DIV | flex-row-none | background-color: lightblue;
  MAIN | DIV | flex-row-1 | 
  SIDEBAR | MAIN | flex-row-1 min-max-width-400 margin-15 | background-color: orange;
  DIV | MAIN | flex-none tab-header margin-right-10 width-40 | 
  DIV | DIV | vertical-text | 
  ARTICLE | MAIN | flex-row-3 align-items-center justify-content-center | background-color: cornsilk;
  DIV | MAIN | flex-none tab-header margin-left-10 width-40 | 
  DIV | DIV | vertical-text | 
  ASIDE | MAIN | flex-row-1 min-max-width-400 margin-15 | background-color: mistyrose;
  FOOTER | DIV | flex-row-none justify-content-end | background-color: lightgreen;

  Element | Host | Content
  --- | --- | ---
  DIV |  |  
  HEADER | DIV | header content here...
  MAIN | DIV | 
  SIDEBAR | MAIN | sidebar content here...
  DIV | MAIN | 
  DIV | DIV | Left tab
  ARTICLE | MAIN | main content here...
  DIV | MAIN | 
  DIV | DIV | Right tab
  ASIDE | MAIN | aside content here...
  FOOTER | DIV | footer content here...


  ## Events
  The following are the events on the elements:

  Element | Attribute | Mode | Action
  --- | --- | --- |---
  DIV | click | delegate | actions.toggleSidebar() 
  DIV | click | delegate | actions.toggleAside() 

5. Save you work.

6. Click the Actions tab and enter the following code:

  ```javascript
  function (that, V) {

    function toggleSidebar() {
        var sb = document.querySelector('#sidebar-tab');
        if (sb && sb.classList.contains('close-tab')) {
          sb.classList.remove('close-tab');      
        } else {
          sb.classList.add('close-tab');      
        }
      }
     
     function toggleAside() {
        var sb = document.querySelector('#aside-tab');
        if (sb && sb.classList.contains('close-tab')) {
          sb.classList.remove('close-tab');      
        } else {
          sb.classList.add('close-tab');      
        }
      }
    
   return {
      toggleSidebar: toggleSidebar,
      toggleAside: toggleAside
    };
  }
  ```

7. Save your work.

8. Click on the Preview button and you should see something like the following:

  ![Tutorial Container Preview](../wiki/images/tutorials/tutorial-container-preview.gif)

That it! You have created your first form with bindings! Congratulations!
