### Distro-specific steps

**NixOS:**

Create a `shell.nix` for temporary FHS-compatible shell:

```nix
{ pkgs ? import <nixpkgs> {} }:

(pkgs.buildFHSEnv {
      name = "calyxos-device-flashing";
}).env
```

Enter it with `nix-shell`.
