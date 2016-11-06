Here are the TODO's:

[] Deal with quotes, numbers, literals (i.e., when to add quotes and when not to)

[] Deal with arrays of pairs (so they wrap with braces instead of brackets)

[] Except: what if we truly do want an array of pairs? how do we keep that from being blended into a single object?
    [] The answer: go back to making blank lines meaningful as a grouping indicator. If the pairs are separated by blank lines, then they will not be merged but will stay as separate children of the array.

[] Deal with arrays with only one child, as we pop them, do we need to collapse them down to the single value of the child?

[] Remember to .strip() the underlying Name tokens

[] Wrap some of our longer lines, if possible

[] I've added some logic to deal with raw JSON, but I'm re-thinking it. Of course, being able to drop down into
raw JSON would allow the author to have a true array of pairs, instead of those getting automatically merged into a single object.
