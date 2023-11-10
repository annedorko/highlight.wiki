To make migration to new versions of Highlight easier, all major files intended for customization and personalization now live under the `src/` folder. You will need to keep track of a few custom settings in other files as well if you are doing custom theming, such as tailwindcss.config.js for custom fonts.

# Backup Your Content

To migrate from v0.0.1 (initially launched in 2021) to v0.1.0+ (now available in 2023) set aside these files from the old version of Highlight:

```
assets/*
pages/*
resume/*
templates/*
config.yaml
```

# Install a Fresh Copy of Highlight

You can discard the rest of your project and re-clone or use the Github Template feature to create a new Highlight project and follow [the updated instructions for installation](https://github.com/annedorko/highlight/wiki/Installation).

# Add Your Customized Content

Once the new version of Highlight is set up, you can overwrite the new `src/` folder contents with the above folders and their associated files.

Your new Highlight project should now feature all of your existing content without conflicts. Please [create an issue](https://github.com/annedorko/highlight/issues) if you run into trouble.