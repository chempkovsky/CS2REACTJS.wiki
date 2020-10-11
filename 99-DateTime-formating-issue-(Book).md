- Please take a close look at two last slides of the article
  - 96 Add Book Lform to navigation bar (Material UI)

https://github.com/chempkovsky/CS2REACTJS/wiki/96-Add-Book-Lform-to-navigation-bar-(Material-UI)

- Please take a close look at two last slides of the article
  - 97 Add Book Lform to navigation bar (Fluent UI)

https://github.com/chempkovsky/CS2REACTJS/wiki/97-Add-Book-Lform-to-navigation-bar-(Fluent-UI)

- "Publication date"-column has a time suffix="12:00:00AM"

- On the other hand, "Completion date"-column is shown without time suffix. 
- Look at the last slide of the article: 85 Add Manuscript Lform to navigation bar (Material UI)

https://github.com/chempkovsky/CS2REACTJS/wiki/85-Add-Manuscript-Lform-to-navigation-bar-(Material-UI)

- Look at the last slide of the article: 86 Add Manuscript Lform to navigation bar (Fluent UI)

https://github.com/chempkovsky/CS2REACTJS/wiki/86-Add-Manuscript-Lform-to-navigation-bar-(Fluent-UI)

Let's look at the CompletionDate-field of LitManuscript-entity
````csharp
 [Display(Description = "Date Of Manuscript Completion (not Required)", Name = "Completion Date", Prompt = "Enter Completion Date", ShortName = "Completion Date")]
 [DataType(DataType.Date)]
 [Required]
 public DateTime CompletionDate { get; set; }
````
And let's look at the PublicationDate-field of LitBook-entity
````csharp
 [Display(Description = "Publication Date", Name = "Publication Date", Prompt = "Enter Publication Date", ShortName = "Publication Date")]
 public DateTime PublicationDate { get; set; }
````
CompletionDate-field of LitManuscript-entity has additional attribure
````csharp
 [DataType(DataType.Date)]
````
**It affects formatting!!!!!**