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

Returns - `question` : str (if non-chapter type) or array (if chapter type)

## answer

Parameters - `url` : str, `cookie` : str, `userAgent` : str

Returns - `answer` : str (if non-chapter type) or array (if chapter type)