We are in the process of creating this documentation wiki for NUnit, based in part on pages from our website at http://nunit.org. This page gives guidelines for editing the pages. For a list of pages that need to be edited, see [[PAGES NEEDING EDITING]].

###Content Guidelines

* The old NUnit docs contain a lot of history. NUnit 3.0 is a fresh start. For the new docs, leave out info about what version introduced a feature and when various enhancements were introduced. The older docs will remain available for anyone who is interested in the history.

* Some pages contain code examples in multiple languages and use javascript to switch between them. These can either be converted to static displays without switching or be reduced to C# examples only. We'll create some separate example pages for other languages. All the javascript and special blocks associated with switching the language should be removed.

###Formatting Guidelines

 * **Titles** Many pages have a title line specified as the first line. These are not needed under the wiki, which displays the title automatically. These lines should be removed.

 * **PHP** Some pages include PHP code that needs to be removed and replaced. Most frequently, it is code to display a link to another page, so you can just use double square brackets instead.

 * **HTML** Since the common HTML elements we use are accepted in GitHub Markdown pages, it isn't necessary to change to Markdown unless you are doing substantial editing. If you do change the format to Markdown, use the following equivalences:

   * **Headers** Use the same number of # marks before the header text as the level of the header. That is, &lt;h3&gt; becomes ###. Be sure to remove the ending tag.

   * **Paragraphs** Remove all &lt;p&gt; and &lt;/p&gt; elements. Use a blank line between paragraphs.

   * **Line break** If a &lt;br/&gt; tag is absolutely needed, just leave it in place.

   * **Code blocks** Precede with \`\`\`C# and follow with \`\`\`.

   * **Non-code preformatted blocks** use the \`\`\` fence before and after

   * **Inline code elements** Format like `this`: \`this\`

   * **Tables** Use the standard Markdown Header for a table or leave as HTML. Here's a Markdown example - click 'Edit' to see the code.

                  |   Name          |   Language      |
                  |-----------------|-----------------|
                  | Henri           | French          |
                  | Brutus          | Latin           |
                  | Dante           | Italian         |
