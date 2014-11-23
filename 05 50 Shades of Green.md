Do you need to have 50 different greens in your app that are indistinguishable to the naked eye? Can you easily identify the colors used for the apps branding, or are they defined in multiple files?

- Create a `swatch-colors.xml` to list all your color resources, with IDs that aren't color-bound (use "text_primary_1" instead of "text_light_grey"). This is the _only_ file in which you are allowed to _define_ colors.
- Any other reference to a color in the project should redirect to a resource in this file (no redirects to `@android:color/xyz` either).
- Delete color resources that aren't used in the app. Do it now. Go.

Your designers will be able to edit `swatch-colors.xml` and changes will propagate throughout the app; because IDs aren't named after the color, there won't be any semantic clashes when you change the value of a color resource.

You'll have a single swatch of colors which you can talk to your designers about. This allows you to address concerns like "these colors look the same, but have different values - is one of them a mistake?" or the designer can be like "are we really using 30 different colors in this app..? Maybe we need a review".

For Wutson, for every `xyz-styles.xml` file we have, we'll have an accompanying `xyz-colors.xml` which will define the colors used by styles in that file. According to the rules above, `xyz-colors.xml` won't define any new colors, but just aliases for the existing colors.
