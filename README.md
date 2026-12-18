# pie-wayland-protocols

pie-wayland-protocols provides Wayland protocol definitions for PIE.
With `pie_iosurface_v1`, clients share IOSurfaces with the compositor
through Mach ports. IOSurfaceTimelines tell each side when it can use
a buffer. The compositor recommends pixel formats and memory layouts
for each surface and identifies pairs suitable for direct scan-out.
Version 2 adds YCbCr IOSurfaces with several planes or sub-sampled
chroma, and a colour description for each such buffer.

With `pie_gamepad_v1`, the compositor sends gamepad input to the client
whose surface has or would have keyboard focus. The seat need not have
a keyboard. A compositor grab suspends gamepad input. Apps don't open
the input devices.

## Finding the protocol

For a PIE cross build, add this line to `debian/rules` after including
`/usr/share/pietoolchain/rules.mk`.

    PIE_SYSROOT_DIRS += usr/share/pie-wayland-protocols

This copies the XML into the sysroot. The rules already copy the
`.pc` file. Use the target `pkg-config` in a make recipe.

    $(PIE_PKG_CONFIG) --variable=pkgdatadir pie-wayland-protocols

Append `pie/pie-iosurface-v1.xml` or `pie/pie-gamepad-v1.xml` to the
directory it prints.

## Licences

The protocol XML uses the MIT licence. The packaging, workflow and
documentation use BSD-2-Clause. See `debian/copyright` for both texts.
