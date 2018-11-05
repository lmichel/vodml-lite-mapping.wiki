## The vodml-lite-mapping vs the current proposal

This alternative mapping syntax keeps the same basics as the current proposal:
* The mapping is located in a  &lt;VODML&gt; block, child of &lt;VOTABLE&gt;.
* The mapping elements are arranged in a way denoting the model structure.
* The  &lt;VODML&gt; block starts with a list of implemented models.
* There is one  &lt;TEMPLATES&gt; per mapped &lt;TABLE&gt;. `<TABLE>`
* There is one   &lt;GLOBALS&gt; block containing data shared by the whole mapping.

There are however significant differences:
* The simplified syntax is more design to be flexible than to follow an pure ORM strategy.
* The mapping as an explicit entry point, telling to the client whit is the VOTable content.
* Processing this alternate syntax require for the client to apply rules not states in the VOTable itself.

## Table of Content
* [Syntax guidelines](guidelines)
* [Generating a mapping block](mapping-factory)
* [Reading the mapping block](mapping-reading) 