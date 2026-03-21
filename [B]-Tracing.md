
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

This is one of the better ways to hand-code the enter and exits methods for a template-generated procedure. You wrap it around the RUN method, and however the procedure exits, the exit gets trapped and reported to DebugView++. The entry and exits methods produce the DebugView++ output with the correct string literals that can be color-coded.

Please note there are compile-time flags that turn on or off the specific enter and exits methods. This allows you to concentrate your tracing methods. 

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_01.png)
##

Inside the template-generated or hand-coded procedure, you have a routine. That is where you use the enterDo and exitsDo methods. The entryDo and exitsDo methods produce the DebugView++ output with the correct string literals that can be color-coded.

Please note there are compile-time flags that turn on or off the specific enterDo and exitsDo methods. This allows you to concentrate your tracing methods.

![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_02.png)
##

This specific screen capture shows what happens when the application starts executing and you are using DebugView++ 


![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_03.png)
##
![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_04.png)
##
![A](https://github.com/RobertArtigas/UDRA/blob/main/ImagesWiki/UDRA_TRACE_05.png)
##


##

[Code](https://github.com/RobertArtigas/UDRA) 
[Wiki](https://github.com/RobertArtigas/UDRA/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

Never automate something that can be eliminated, and never delegate something that can be automated or streamlined. Otherwise, you waste someone else's time instead of your own, which now wastes your hard-earned cash. <br/>
_**-- Tim Ferriss**_ <br/>

##