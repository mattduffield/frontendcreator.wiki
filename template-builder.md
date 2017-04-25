# Template Builder

![Template Builder](images/template-builder.gif)

The template builder allows you to quickly create templates that work off of entities. To allow for the most flexibility, you must provide a sample entity. The easiest way to do this is create an entity first in the **Entity Builder** and then copy the JSON and simply paste it in the Sample Entity tab.

The Template tab allows you to create templates quickly and render them on the right side. You have the option to use placeholders for where string interpolation will occur or simply provide your own. 

Most of the templates created by **FrontEnd Creator** embed styles into the template so that you can visualize them immediately. However, it is recommended that you pull those styles and put them in a Styles editor and reference them in the corresponding screen which will host the template.

The template builder has the following properties:

* ID - this is readonly and represents the template ID
* Name - this is the name of the template
* Description - this is the description of the template
* Template Type - this determines what type of template you are building. You have the following options:
  * Form Edit - this type represents an editable form for use with a single record. It will only show the Sample Entity tab
  * Form View - this type represents a view only form for use with a single record. It will only show the Sample Entity tab
  * Table Edit - this type represents an editable table for use with multiple records. It will only show the Sample Entity tab
  * Table View - this type represents a view only table for use with multiple records. It will only show the Sample Entity tab
  * Layout (Single Record) - this type allows you to provide a template for use with a single record using the Template tab
  * Layout (Multiple Records) - this type allows you to privide a template that will repeat across multiple records using the Template tab
* Order - this represents the order in which you would want the templates displayed for selection
* Number of Records - this indicates the number of records to be generated while previewing the template. It default value is one (1)

After the properties section, you have the Preview section. It contains two buttons and the preview area. The following is a description of each button:
* Refresh - this button will re-render the template and apply any data if any placeholders have been used. The mnemonic to execute this button is `Ctrl|Cmd + R`
* Reload - this button will re-load data based on the `Number of Records` propertry. You still need to click the Refresh button to re-render the template with the new data. The mnemonic to execute this button is `Ctrl|Cmd + D`



[ <- Previous ](application-export) | [ Home ](home) | [ Next -> ](translation-builder)
