Endpoint: /api/v2/highlight

## Parameters

| Parameter | Description | Explanation |
|---|---|---|
| t | Search Terms | (see the definition in [TermSearch](./TermSearch)) |
| modules | A case insensitive, comma separated list of module abbreviations. | "Modules" are Bible versions, including original languages and modern translations. A list of valid module abbreviations may be found at the [module](https://github.com/parabible/parabible-server-2/wiki/module) endpoint. |
| corpusFilter | A book + chapter/verse reference. | Books currently only include the Protestant canon but Parabible aspires to handle additional literature (e.g., the Apostolic Fathers [**now included!**]). |

Example: [/api/v2/highlight?t.0.data.lexeme=אֱלֹהִים&modules=ETCBC BHSA&corpusFilter=gen1](https://dev.parabible.com/api/v2/highlight?t.0.data.lexeme=אֱלֹהִים&modules=ETCBC%20BHSA&corpusFilter=gen1)

## Returns

The `data` property contains an array in the form:

```ts
type WordToHighlight = {
    uid: string
    moduleId: number
    wid: number
}
```