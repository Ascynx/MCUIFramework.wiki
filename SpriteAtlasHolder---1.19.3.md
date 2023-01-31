My findings on how it works + custom AtlasSource implementation

Firstly in 1.19.3, it is required to have an atlas json.

That json will be placed under your mod's namespace under /atlases

The default format is like the following

```json
{
  "sources": [
    {
      "type": "directory",
      "source": "the/path", //don't include namespace or /textures/ into it
      "prefix": "a/sprite/id/prefix"
    },
    {
      "type": "single",
      "resource": "the/path/to/the/texture" //doesn't have the extension, also don't include /textures/ into it
    },
    {
      "type": "filter",
      "pattern": {
        "namespace": "the_namespace_regex", //non required, didn't really understand how it worked
        "the_path": "the_path_regex" //non required, didn't really understand how it worked
      }
    },
    {
      "type": "unstitch",
      "resource": Identifier, //probably the identifier of the resources or atlas
      "regions": List<Unknown> //the CODEC was only referring to a non empty list, don't know the type
      "divisor_x": Double, //not required
      "divisor_y": Double //not required
    }
  ]

}
```

It's also possible to create your custom Atlas Sources

[Example](https://github.com/Ascynx/MCUIFramework/blob/eac61c1384fa57096235da88bc3f51013ebc3f15/src/main/java/ch/njol/minecraft/uiframework/atlas/NamespacedAtlasSource.java)

The class needs to implement AtlasSource
it needs to have:

An overriding load(ResourceManager, AtlasSource.SpriteRegions) method, used to find and register the sprite(s)

An overriding getType method which returns the registered Atlas source

and the codec (see net.minecraft.client.texture.atlas.DirectoryAtlasSource)


when that's done, [you can register your atlas source using an accessor on the register method of the AtlasSourceManager](https://github.com/Ascynx/MCUIFramework/blob/eac61c1384fa57096235da88bc3f51013ebc3f15/src/main/java/ch/njol/minecraft/uiframework/mixins/AtlasSourceManagerAccessor.java) (don't forget to register it BEFORE the resources are first loaded).

In this case it is registered when the [AtlasSourceManager is first loaded](https://github.com/Ascynx/MCUIFramework/blob/eac61c1384fa57096235da88bc3f51013ebc3f15/src/main/java/ch/njol/minecraft/uiframework/mixins/AtlasSourceManagerMixin.java).

For example there is in this mod NamespacedAtlasSource which it's sole purpose is a more limiting version of DirectoryAtlasSource, it does pretty much the same except the fact that it verifies the namespace as well.

To use it

```json
{
  "source": [
    {
      "type": "namespace",
      "source": "see directory format",
      "namespace": "the-namespace-of-the-mod",
      "prefix": "see directory format"
    }
  ]
}
```