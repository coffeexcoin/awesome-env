## Better App Router paths in editor tabs

Credit: [@lukeshiels: X](https://x.com/lukeshiels/status/1998819174227857685?s=46)

```json
{
    "workbench.editor.customLabels.patterns": {
        "**/app/**/{page,layout,index}.{extname}": "(${dirname})/${filename}.{extname}",
        "**/index.{extname}": "${dirname}/index.${extname}"
    }
}
```

![nextjs-paths image](nextjs-paths.1.png)


