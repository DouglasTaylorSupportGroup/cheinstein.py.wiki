## Functions

| Function    | Parameter                     | Return                     | Description                                        |
| ----------- | ----------------------------- | -------------------------- | -------------------------------------------------- |
| `checkLink` | url                           | isChapter (Boolean)        | Checks if the Chegg link is a chapter type or not. |
| `question`  | url, cookie, userAgent        | answer (String or Array)   | Gets question data from Chegg.                     |
| `answer`    | url, cookie, userAgent        | question (String or Array) | Gets answer data from Chegg.                       |

## checkLink

Parameters - `url` : str

Returns - `isChapter` : Boolean

## question

Parameters - `url` : str, `cookie` : str, `userAgent` : str

Returns - `question` : str

> **Note**: Each image that is in the question will return the link of the image in placement of the actual image in the text from Chegg. Also, bolds are formatted with ** due to this library being mainly made for [EinsteinBot](https://github.com/DouglasTaylorSupportGroup/EinsteinBot), our Discord bot.

### Return Examples

<details>
    <summary>Normal Questions</summary>
    <ul>
        <img src="https://cdn.hayasaka.moe/uevcft3dccbf.jpg" />
    </ul>
</details>
<details>
    <summary>Textbook Questions</summary>
    <ul>
        <img src="https://cdn.hayasaka.moe/c4xe9i97w7l0.jpg" />
    </ul>
</details>

## answer

Parameters - `url` : str, `cookie` : str, `userAgent` : str

Returns - `answer` : str (if non-chapter type) or array (if chapter type, each step is one value in the array)

> **Note**: Each image that is in the solution will return the link of the image in placement of the actual image in the text from Chegg. Also, bolds are formatted with ** due to this library being mainly made for [EinsteinBot](https://github.com/DouglasTaylorSupportGroup/EinsteinBot), our Discord bot.

### Return Examples

<details>
    <summary>Normal Answers</summary>
    <ul>
        <img src="https://cdn.hayasaka.moe/qj6kjcedx2sx.jpg" />
    </ul>
</details>
<details>
    <summary>Textbook Answers</summary>
    <ul>
        Each step is one value in the array.
        <img src="https://cdn.hayasaka.moe/q297do6shgo5.jpg" />
    </ul>
</details>