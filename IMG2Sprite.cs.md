The IMG2Sprite class handles loading an image and converting it to a Sprite through a series of function calls.

## Functions

- `static Texture2D LoadTexture(string FilePath)`
  - LoadTexture loads a PNG or JPG file from disk to a Texture2D object, returning the object if successful or `null` if it fails.
- `static Sprite LoadNewSprite(string FilePath, float PixelsPerUnit = 100.0f, SpriteMeshType spriteType = SpriteMeshType.Tight)`
  - LoadNewSprite takes `FilePath` and passes it to `LoadTexture`. LoadNewSprite then returns the result of Unity's built-in [`Sprite.Create`](https://docs.unity3d.com/ScriptReference/Sprite.Create.html) function.
- `public static Sprite ConvertTextureToSprite(Texture2D texture, float PixelsPerUnit = 100.0f, SpriteMeshType spriteType = SpriteMeshType.Tight)`
 - ConvertTextureToSprite takes an existing texture (as opposed to an image) and converts it to a Sprite using Unity's built-in [`Sprite.Create`](https://docs.unity3d.com/ScriptReference/Sprite.Create.html) function.
