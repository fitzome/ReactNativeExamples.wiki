Start using custom fonts and create amazing apps. 
We are gonna use [Rubik](https://fonts.google.com/?query=rubik&selection.family=Rubik) font from Google Fonts.

### #1 Adding the Assets

Create an assets folder in the root of your project. Then create a fonts folder inside it. Finally, copy your font files inside.

```
assets/fonts/font.ttf
```

On Android, copy the font files to /android/app/src/main/assets/fonts

```
/android/app/src/main/assets/fonts/font.ttf
```
### #2 Create the react-native.config.js file

Create a file called react-native.config.js in your root folder project. Then add the following code:

```
module.exports = {
    assets: ['./assets/fonts/']
};
```

Then, run the following command in your terminal:

```
react-native link
```

### #3 Use the Font

```
const styles = StyleSheet.create({
    text: {
        fontFamily: 'Rubik-Regular',
    }
});
```

Made with 💓 in GDL. 