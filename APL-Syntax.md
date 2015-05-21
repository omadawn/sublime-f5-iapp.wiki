# About #
F5's Application Presentation Language (APL) is the language used to create the 'wizard' which is displayed to a user who is deploying an Application Service on a BIG-IP. I.E. Running the template which you have created.

[The APL home page is here](https://devcentral.f5.com/wiki/iApp.APL.ashx) which gives a good overview. The latest version of [the Developers Guide can be found here](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/bigip-iapps-developer-11-4-0.html). You can also download a PDF of that guide from the same location.

# APL Elements #
APL Elements are broken up into three categories in the 'Functional Definition' as well as the developers guide. However they then go on to describe the text definitions element (named simply 'text') which I will include under 'Functional Elements' below.

## Value Elements ##
Value elements are ultimately the elements which collect data used by the implementation script. They can be considered variables for the purpose of implementation though table and row below actually become variables to the implementation script they only do so if you have value elements to actually collect user input nested inside of them.

The value elements are:

* string
* password
* choice
* editchoice
* multichoice

## Layout Elements ##

* section
* row
* table


## Functional Elements ##

* include
* define (which can contain another element called group)
* optional
* message
* text


# Recommendations from F5 #
* Forward definition order
* No nested sections
* No nested tables
* No TCL insertion inside optionals 
* Optionals inside tables must depend on elements outside the table

The note 'No TCL insertion inside optionals' is somewhat misleading. TCL inside an option will actually be executed. However the results of that execution will not be available to the implementation script. They will be available elsewhere in the presentation section.