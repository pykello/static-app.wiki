Welcome to the static-app wiki!


```
st = Prog::StaticAppNexus.assemble(
  Project.first.id,
  "https://github.com/pykello/static-app",
  "main",
  "./deploy.sh",
  "build")
```


```
st = Prog::StaticAppNexus.assemble(
  Project.first.id,
  "https://github.com/pykello/virtqio/",
  "main",
  "./deploy.sh",
  "build")
```