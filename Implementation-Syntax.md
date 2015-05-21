# About #
The implementation section of an iApps Template defines an 'implementation script' which will be interpreted by the scriptd process. This happens either when a user clicks 'finished' after filling out the wizard defined by the presentation section, when a user issues the ```tmsh create sys application service <service name> template <template name> variables add { <variable details> }``` command or when an application service is created via iControl.

# Implementation Details Documentation. #
Documentation on the implementation section is pretty sparse. In fact the sum total [copied from here](https://devcentral.f5.com/wiki/iApp.implementation.ashx) consists of.

>This page is for specifics on the iApp implementation details. More to come.
>
>    Special Variables
>        $tmsh::app_name - this returns the name of your iApp
>        $::section_name__element_name - this returns the value of the form data from the specified 
> element in the specified section. Note the double underscore between section and element. Also note
> that it would be unwise to use a double underscore in section and element names within the 
> presentation APL.

The reason for this is because basically other than those two changes the entirety of the implementation section is simply [tmsh scripting](https://devcentral.f5.com/wiki/tmsh.HomePage.ashx).

In addition to the tmsh syntax however all of the built in iApps templates use a custom library. In pre TMOS 11.4 this was f5.apl_common however with the changes in 11.4 they also switched to a new include called [the iApp Utility Package](https://devcentral.f5.com/wiki/iApp.iApp-Utility-Package.ashx) which is better documented.
