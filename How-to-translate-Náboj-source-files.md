## General guidelines

  - Feel free to alter the story of the problems, but keep the solution consistent with your translation.
  - Names of the characters are usually not important, if they do not make sense or are inappropriate in your language, you should change them.
  - Line length should not exceed 120 characters, except in math or captions. This is to 

### Formatting
  - Please keep the spacing around pictures. There should be one empty line before and after the `@NP` tag:

    ` `

    `@NP{}{}{}{}`

    ` `


### Please do translate
  - raw text wherever applicable
  - picture captions:
    
    `@NP{picture.pdf}{40mm}{Freddy's supersonic car}{fig:freddycar}`
  should become
    `@NP{picture.pdf}{40mm}{Freddieho nadzvukové auto}{fig:freddycar}`
  - answers
  

### Do not translate

 - custom tags `@NP`, `@E` themselves
 - LaTeX commands, such as `\text`, `\left(`, `\right)`, `\mathrm`, `\begin{aligned}`, `\end{aligned}`...
 - problem directory names or any file names (`problem.md`, `meta.yaml`, picture files...)
 - cross-reference labels, such as `{#eq:angles}` or `[-@fig:wheel]`