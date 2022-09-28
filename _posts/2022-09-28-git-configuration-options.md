---
layout: post
title: git configuration options
order: 2
---

There are three levels of settings:
- System 
- Global 
- Repository

Precedence: Repository (highest) > Global > System (lowest)

You can use the following command to list all the config options along with their source 
```
git config --list --show-origin | cat | code -
```

`| code -` is used to pipe the output to the current VS Code window ([Ref](https://stackoverflow.com/a/47822943/2806163))


## References
- <https://stackoverflow.com/questions/389289>
