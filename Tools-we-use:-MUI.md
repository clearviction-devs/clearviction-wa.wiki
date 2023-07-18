# Material UI

## Components

### Container

The container centers your content horizontally. It's the most basic layout element.

A fluid container width is bounded by the maxWidth prop value.

```javascript
<Container maxWidth="sm">
```

[`<Container /> API`](https://mui.com/material-ui/api/container/)

### Box

The Box component serves as a wrapper component for most of the CSS utility needs.

[`<Box /> API`](https://mui.com/material-ui/api/box/)

### Button

**Buttons allow users to take actions, and make choices, with a single tap.**

```javascript
<Button variant="text">Text</Button>
<Button variant="contained">Contained</Button>
<Button variant="outlined">Outlined</Button>
```

#### Basic button
The Button comes with three variants: text (default), contained, and outlined.

#### Text button
Text buttons are typically used for less-pronounced actions, including those located: in dialogs, in cards. In cards, text buttons help maintain an emphasis on card content.

#### Contained button
Contained buttons are high-emphasis, distinguished by their use of elevation and fill. They contain actions that are primary to your app.

#### Outlined button
Outlined buttons are medium-emphasis buttons. They contain actions that are important but aren't the primary action in an app.

Outlined buttons are also a lower emphasis alternative to contained buttons, or a higher emphasis alternative to text buttons.

[`<Button /> API`](https://mui.com/material-ui/api/button/)

### Paper

In Material Design, the physical properties of paper are translated to the screen. The background of an application resembles the flat, opaque texture of a sheet of paper, and an application's behavior mimics paper's ability to be re-sized, shuffled, and bound together in multiple sheets.

#### Basic paper

```javascript
<Paper elevation={0} />
<Paper />
<Paper elevation={3} />
```

#### Variants

If you need an outlined surface, use the variant prop.

```javascript
<Paper variant="outlined" />
<Paper variant="outlined" square />
```

#### Elevation

The elevation can be used to establish a hierarchy between other content. In practical terms, the elevation controls the size of the shadow applied to the surface. In dark mode, raising the elevation also makes the surface lighter.

The change of shade in dark mode is done by applying a semi-transparent gradient to the background-image property. This can lead to confusion when overriding the styles of Paper, as setting just the background-color property will not affect the elevation-related shading. To ignore the shading and set the background color that is not affected by elevation in dark mode, override the background property (or both background-color and background-image).

[`<Paper /> API`](https://mui.com/material-ui/api/paper/)

### Typography

Use typography to present your design and content as clearly and efficiently as possible.

#### Component

The Typography component makes it easy to apply a default set of font weights and sizes in your application.

#### System props

As a CSS utility component, the Typography supports all [system](https://mui.com/system/properties/) properties. You can use them as prop directly on the component. For instance, a margin-top:

```javascript
<Typography mt={2}>
```

#### Accessibility

A few key factors to follow for an accessible typography:

- Color. Provide enough contrast between text and its background, check out the minimum recommended [WCAG 2.0 color contrast ratio](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-contrast.html) (4.5:1).
- Font size. Use [relative units (rem)](https://mui.com/material-ui/customization/typography/#font-size) to accommodate the user's settings.
- Heading hierarchy. [Don't skip](https://www.w3.org/WAI/tutorials/page-structure/headings/) heading levels. In order to solve this problem, you need to [separate the semantics from the style](https://mui.com/material-ui/react-typography/#changing-the-semantic-element).

[`<Typography /> API`](https://mui.com/material-ui/api/typography/)

## Props

### SxProps

All system properties are available via the [sx prop](https://mui.com/system/getting-started/the-sx-prop/). In addition, the sx prop allows you to specify any other CSS rules you may need. Here's an example of how you can use it:

```javascript
import * as React from 'react';
import Box from '@mui/material/Box';

export default function BoxSx() {
  return (
    <Box
      sx={{
        width: 300,
        height: 300,
        backgroundColor: 'primary.dark',
        '&:hover': {
          backgroundColor: 'primary.main',
          opacity: [0.9, 0.8, 0.7],
        },
      }}
    />
  );
}
```

## More info

- [Docs](https://mui.com/)