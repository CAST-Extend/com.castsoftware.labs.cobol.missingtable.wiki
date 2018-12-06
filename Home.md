# Welcome to the cobolMissingDB2Table wiki!

## # Objective:

This extension was designed to be used during Mainframe Cobol applications on-boarding phase, to help avoid missing tables/db objects. This can be very useful for instance in a Function Point measurement context.

## ## When should it be used?

During the initial analysis iteration in order to help detect incomplete database code delivery. Once identified by the extension, the missing db objects are supposed to be replaced with the actual database artifacts by completing the DB code delivery and then rerunning the analysis.

## # How does the extension work?

The extension tries to detects missing tables by scanning Cobol Programs.