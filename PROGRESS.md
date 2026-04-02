# IOR Texture Feature Progress

## Task: Per-texel IOR control for translucent materials

### Files modified:
- [x] `rtx_material_data.h` - Added IorTexture to translucent material X-macro
- [x] `shared_constants.h` - Added TRANSLUCENT_SURFACE_MATERIAL_FLAG_USE_IOR_TEXTURE flag
- [x] `rtx_materials.h` - Added m_iorTextureIndex to RtTranslucentSurfaceMaterial
- [x] `surface_material.h` - Added iorTextureIndex to GPU struct using padding slot data[0]
- [x] `translucent_surface_material_interaction.slangh` - Sample IOR texture and remap
- [x] `rtx_scene_manager.cpp` - Wire up IOR texture loading
- [x] `rtx_remix_api.cpp` - Wire up IOR texture in API
- [x] `remix_c.h` - Added iorTexture field to remixapi_MaterialInfoTranslucentEXT
- [x] `remix.h` - Updated C++ wrapper for iorTexture

### IOR Remapping:
- Texture R channel [0,1] -> IOR [1.0, 3.0]
- Formula: `lerp(float16_t(1.0), float16_t(3.0), iorSample.r)`
- Zero cost when texture not present (conditional sampling with flag check)

### Implementation Details:
1. Added new flag `TRANSLUCENT_SURFACE_MATERIAL_FLAG_USE_IOR_TEXTURE` at bit position 3
2. iorTextureIndex stored in first padding slot (data[0] -> data[16] of GPU struct)
3. Shader checks flag AND validates texture index before sampling
4. When texture is present, per-texel IOR overrides the constant refractiveIndex
5. USD token: `ior_texture`
6. Public API extended with iorTexture field in MaterialInfoTranslucentEXT

### Progress Log:
- Implementation complete
