Format: `lib://<library>$path/to/image.png`

Fayde gives you the ability to embed resources such as images in a library.  By default, Fayde will correctly resolve `<Image Source="..." />` and `<ImageBrush ImageSource="..." />`.  

Given a library `library1` configured in [`fayde.json`](Fayde.json) with a `base: "lib/library1"`.  Fayde resolves `<Image Source="lib://library1$images/gear.png" />` to `lib/library1/images/gear.png`.

This functionality can be used for other resources. 
```typescript
var appRelUrl: string = Fayde.TypeManager.resolveResource(new Uri("lib://library1$config.json"));
```