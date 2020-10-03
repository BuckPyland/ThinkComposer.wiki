# TODO List

## Easier
* UI tweaks to fixup item alignment and make it "look better". -- **Ongoing**
* Convert PDF manual to editable Word document. -- **Done**
    * The PDF manual was originally created in Word, but the original document wasn't included in the original source code release. I reverse-engineered the PDF to Word and cleaned up the results. Now, the manual is editable again.
* Remove dead code and unused variables to reduce warnings on build.
* Totally remove everything related to licensing and product updates since they are effectively dead.
## Harder
* Target newer version of .NET to take advantage of its capabilities.
    * This includes refactoring code to use newer capabilities of C#.
* Update AvalonEdit, DotLiquid and PdfSharp to newer versions.
* Change how Compositions and Domains are saved by serializing resources to XML rather than binary content.
## Really hard
* Revamp the UI to work more like modern Windows apps.