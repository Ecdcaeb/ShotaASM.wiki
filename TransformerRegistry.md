[`TransformerRegistry`](https://github.com/Ecdcaeb/ShotaASM/blob/main/src/main/java/mods/Hileb/shotaasm/api/TransformerRegistry.java) is the layer for foundation.

To prevent breakage from API changes, and to provide a pure Lambda experience, it's here.

Recommend use lambda to avoid the using of type name.

### Methods

    public static void registerExplicitTransformer(final int priorty, final IExplicitTransformer transformer, String... targets) 

    public static void registerASMExplicitTransformer(final int priorty, final Consumer<ClassNode> transformer, String... targets) 

    public static void registerASMExplicitTransformer(final Consumer<ClassNode> transformer, String... targets)

    public static void registerExplicitTransformer(IExplicitTransformer transformer, String... targets)

    public static void registerClassTransformer(IClassTransformer transformer)

    public static void unregisterClassTransformer(IClassTransformer transformer)