## text parts
[reference for Leiden +](http://papyri.info/editor/documentation?docotype=translation)

####AIO conversion
decisions might be made on the basis of italicized text 
notes with @type will be used to distinguish different cases.

#### EpiDoc
translation should follow the same structure of the text and therefore similar guidelines.
`@xml:id` could be used to identify corresponding parts of text, translation, apparatus criticus, translation apparatus. 

`<div xml:lang="en" type="translation" xml:space="preserve"><div n="a" type="textpart"><p>text</p></div></div>`
L+: `<T=.en<D=.a <=text=>=D>=T>`


## Linebreaks
Although there are `<lb/>` (L+: `\n\n`) in many translations, it is not advisable to use them into a translation. Also for verse texts the translation might choose a different and more adequate meter and thus use more or less lines than the original text becoming a deceiving way to connect text and translation. only div should be reliable ways to point to logical parts of the text.
could be used for mapping purposes only but tends to be a formatting requirement rather than markup

## alternative restorations and consequently alternative translations
should be marked up in the same way in the text and in the translation
example: [in]side or [out]side
should be 
`<supplied reason="lost"><choice><seg>in</seg><seg>out</seg></choice></supplied>side`
L+: `[<:in|alt|out:>]side`
when no priority can be give, no lem should be used, but just rdg

## alternative translations of a clear word or phrase in the text
example: inside or outside 
`<choice><seg>inside</seg><seg>outside</seg></choice>`
L+: `<:inside|alt|outside:> ` **ok?**


## restored text in translation
should always be indicated. projects might decide as AIO not to indicate some types of certain restoration, but are encouraged to mark it up and visualize it according to their needs.

## gaps
any gaps should always be indicated just by `<gap reason="lost"/>`
L+: `...`
note that the @reason="illegible" remains possible, is simply not used for AIO.
 
## people and place
This should be in separate annotations. Perseids has already tools to do so. There is no problem nevertheless to add ids when only the translation is available online.

## translitterated text
`<term target='hokratistos' xml:lang='la'>vir egregius</term>`
L+: `<vir egregius~la=hokratistos>`

## Rubrics and notes
`<note>Top right sideways</note>`
L+: `/*Top right sideways*/`

`Xypete<note type="tribe">VII</note>`
L+: `Xypete/*tribe|VII*/`