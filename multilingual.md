# Multilingual Builder

The multilingual builder gives you the ability to enable your application to support multiple languages. It stores each of the language resource files on the server and only loads the one you need. The following is a screenshot of a new user right after they have logged in and set their avatar.

![Multilingual Projects](images/demo-projects.png)

When you click on the Multilingual Builder button at the bottom of the screen, you will be presented wit the following screen:

![Multilingual Form](images/multilingual-form.png)

Here you can see that we have several resources created. By convention, all related resources have the same name but are assigned a different `Language`. We also use the `Group With` field to tag all related resources together.

You can add mappings which are simply `name` and `value` pairs.

Here is a screenshot of what the mappings look like as JSON:

![Multilingual JSON](images/multilingual-json.png)

In order to manage all of the language translations, we use the Microsoft Multilingual App Toolkit. We will go into more detail with the following tutorial as to our workflow. Let's just say that it is pretty easy to create your primary translation and then add more translations as you go.

Here is a screenshot of the Spanish version of our translation:

![Multilingual Form](images/multilingual-form-es.png)

You can see that we are grouping this Spanish version with the `en-US` version as it is our primary version.

Let's now shift gears and look at a simple screen where we want to use this capability. Consider the screenshot below:

![Multilingual Screen](images/multilingual-screen.png)

Notice that we have a new dropdown that allows us to pick our Language Mapping. Also notice that our bindings for our `Label` elements use the following `${lng.<property name>}` notation. 

Every screen has a new `lng` property that exposes the Language Mapping selected.

If we click the `Preview` tab after we save, we will see our screen as follows:

![Multilingual Screen](images/multilingual-screen-preview.png)

Now, if we switch back over to the `Settings` tab and change the `Language Mapping` to `Demo - es` and click the `Save` button, you should now see the following output:

![Multilingual Screen](images/multilingual-screen-preview-es.png)

Hopefully, you can see the power of the Multilingual Builder. 

**Note** We are working to try to make this a seemless experience. We will always load the language selected from the `Settings` tab. If you have provided the language that a user has set as their preferred language, then we will load it as well. We will always fallback to selected language from the `Settings` tab if the corresponding language cannot be found. 


[ <- Previous ](flexbox) | [ Home ](home) | [ Next -> ](tutorials/tutorials)
