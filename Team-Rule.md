# Commit Rule

<pre><code>Example
> "keyword + : + space + description "
- [Feat] get data api function

### Keyword
- feat : Add new features
- fix : fix bugs
- docs : modify documents
- style : code formatting, no code changes, design change
- refactor : refactor
- build : modify build related files 
- chore : small changes, delete files 
- add : add files

</code></pre>


# Branch Names
|Type|Name|Description|
|--|---|-----|
|main|main|production snapshot, up-to-date version|
|dev|dev|basic develop branch|
|feature|feat + issue number|merge to dev|


# PR Title
<pre><code>[Feat] #13: add navbar
</code></pre>

# PR Body

<pre><code>
### Type of PR (Choose at least one)
`Add features`
`Delete features`
`Fix bugs`
`Update dependencies, build-related code`

### Merging branch
feat13-> dev

### Description
Update bootstrap dependencies, route, and add navbar and footer

</code></pre>

