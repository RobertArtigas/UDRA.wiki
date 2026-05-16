
# UDRA [BA] Color Filters

DebugView++ can have filters based on the text that comes through. You can color each line based on a keyword
on that line, and you can use the RegexGroups to color matching patterns inside a line.

##
![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_00.png)
##

# UDRA [BB] Color Trace

Below are the entry/exit methods for procedures. 
You will also find the entrydo/exitdo for routines.

This particular style of building debug is for hand coders. 

##

This is one of the better ways to hand-code the enter and exits methods for a template-generated procedure. You wrap it around the RUN method, and however the procedure exits, the exit gets trapped and reported to DebugView++. The enter and exits methods produce the DebugView++ output with the correct string literals that can be color-coded.

Please note there are compile-time flags that turn on or off the specific enter and exits methods. This allows you to concentrate your tracing methods. 

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_01.png)
##

Inside the template-generated or hand-coded procedure, you have a routine. That is where you use the enterDo and exitsDo methods. The entryDo and exitsDo methods produce the DebugView++ output with the correct string literals that can be color-coded.

Please note there are compile-time flags that turn on or off the specific enterDo and exitsDo methods. This allows you to concentrate your tracing methods.

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_02.png)
##

This specific screen capture shows what happens when the application starts executing and you are using the UDRA templates with DebugView++.
You should be able to see how the color filters help to track what is going on when your application is executing.

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_03.png)
##
This captured image shows the beginning startup sequence of the program execution.

There is a lot to understand here, so we will take this a piece at a time.

**[T01][L002] - - :ENTER {text here}** <br/>
**[T01]** is the thread number. <br/>
**[L002]** is the global-level nested count number. 

Not at the thread level, at the global level. When you call an enter, the count increases by one. When you call an exits the count decreases by one. 

This is an overall count that allows you to keep some sanity as to what you are doing and lets you know when you are in a never-ending recursive loop or you have forgotten to put a matching exists to an entry. It does not prevent errors, but it should make them easier to see when you make them. <br/>

**" - - "** is a visual indicator of the nesting level number. 

Somewhat visually useful so you can see how deep you are nested into procedures or routines from the global perspective. 

The obvious comment will be that this counter is not at the thread level. I am aware of that, and that is a thread debug class that is in testing with no estimated time of release anywhere in the near future. 

The rest of this captured image shows the starting sequence of the program execution with a number of the different coloring features being shown. A little reading of the source code and experimentation will take you a long way.

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_04.png)
##

This captured image shows the ending termination of the program's execution. This shows the symmetry of what comes up must come down. 

The global count at termination must match the global count at initiation. Too much or too little means you have something mismatched, and an investigation is necessary. 

The most common error is having a RETURN before the EXITS in a SOURCE procedure. This can be especially true if you added the generate template debug tracing after the routines had already been created. As they enter and exit, get generated at specific numerical embed points.

Looking at both screen captures shows that in the initiation sequence the program starts at **[L000]** and the termination sequence ends at **[L000]**. 

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_05.png)
##

# UDRA [BC] Trace All Template

While the above section sample debug is based on hand-coded debug statements. The section below is based on template-generated debug statements.

You can see the GLOBAL template adding the basic infrastructure to the application, and the extension template was added to trace through the individual procedures. 

The procedures traced are the Clarion standard %ProcedureTemplate for TODO, SOURCE, WINDOW, FRAME, PROCESS, REPORT, 
and SPLASH. 

If you have any %ProcedureTemplate that are from a third-party vendor, you will have to make the modifications to the templates to include your specific vendors. 

##
![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_ALL_01.png)
##

Looking at the template below, you will see two checkboxes: 1) Generate Trace Code and 2) Generate Trace Code Run. 

The 1) **Generate Trace Code** is there for backward compatibility with previous releases and makes older applications that have not been changed work as they have previously worked before. This specific version puts the ENTER code for the specific procedure at #EMBED(**0005**) and the EXITS code at #EMBED(**9995**). These are specific, and there are constraints associated with exiting out of the procedures early.

The 2) **Generate Trace Code Run** is a bit better since the ENTER and EXITS wrap around the procedure RUN method, allowing a better exit strategy since when an error condition causes a RETURN or EXIT in a different place than #EMBED(**9995**), the debug message will show since that message is still triggered. 

So with the RUN method selection, the #EMBED(**0005**) and #EMBED(**9995**) are not used.

The only exception to this rule is the SOURCE type of procedure since it does not use the RUN method to activate. It still goes through the numbered #EMBED points of **0005** and **9995**. You will need to be aware of the %ProcedureTemplate SOURCE type.

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_ALL_02.png)

_**Notice the checkboxes for the options. Only the first one can be checked on or off. If the first one is on, the second is off. If the first one is off, the second one is on. Only one can be on at any one time. It is a toggle with two checkboxes.**_


##
![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_ALL_03.png)
##
![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_ALL_04.png)
##
![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_ALL_05.png)
##

Here is the first screen when we go into the application. You see when you ENTER and EXITS each procedure.
You can see the travel into Frame, travel through Splash, and the travel into Browse, Form, and Select.

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_ALL_06.png)
##

Here is the screen after you have ENTER and EXITS the Browse, Form, and Select and you are sitting on the Frame before you exit.

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_ALL_07.png)
##

We have exited the Frame application. What is left in the debug view is the trace ENTER and EXITS of all the procedures.

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_ALL_08.png)
##

The screen below shows the display local procedures option. When you enter a procedure it displays the templates
that procedure is using. This allows validation of what is needed or not needed.

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_ALL_09.png)
##

Here is the first screen when we go into the application. You see when you ENTER and EXITS each procedure.
You can see the travel into Frame, travel through Splash, and the travel into Browse, Form, and Select.
This is the same as before; however, additionally, you see the additional templates being used.

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_ALL_10.png)
##

We have exited the application completely. 
What is left in the debug view is the trace ENTER and EXITS of all the procedures.
The local template lists show on ENTER for each procedure.

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_ALL_11.png)
##

[Code](https://github.com/RobertArtigas/UDRA) 
[Wiki](https://github.com/RobertArtigas/UDRA/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

Never automate something that can be eliminated, and never delegate something that can be automated or streamlined. Otherwise, you waste someone else's time instead of your own, which now wastes your hard-earned cash. <br/>
_**-- Tim Ferriss**_ <br/>

##