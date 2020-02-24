![Example](https://firebasestorage.googleapis.com/v0/b/pati-tas.appspot.com/o/ezgif-2-366aeb05a161.gif?alt=media&token=be74fc78-b549-498b-9744-781f243a3393)

***

Learn how to create an animated header using the Animated API.

### #1 Create An Animated Value

```
let SCROLLOFFSET = new Animated.Value(0);
```
### #2 Update the animated value

Update the animated value through the onScroll function in the ScrollView.

```
<ScrollView
 style={{ flex: 1, width: _WIDTH }}
 scrollEventThrottle={16}
 onScroll={Animated.event(
   [{ nativeEvent: {
        contentOffset: {
         y: SCROLLOFFSET
       }
      }
   }]
 )}
>
```
### #3 SetUp Your Animated Components

We are gonna need two animated components: A view to grab the text and the text itself.

```
         <Animated.View
          style={[
            styles.header,
            {
              width: _WIDTH,
            },
          ]}>
          <Animated.Text
            onLayout={e => { TITLE_WIDTH = e.nativeEvent.layout.width; }}
            style={{
              fontFamily: 'Rubik-Medium',
            }}>
            React Native Examples
          </Animated.Text>
        </Animated.View>
```

In the view grap We are gonna animate the **height**, **backgroundColor** and finally **paddingLeft** to align the text. 

```
height: SCROLLOFFSET.interpolate({
          inputRange: [0, 200],
          outputRange: [120, 50],
          extrapolate: 'clamp',
        }),
paddingLeft: SCROLLOFFSET.interpolate({
                inputRange: [0, 200],
                outputRange: [20, ((_WIDTH - TITLE_WIDTH) /5)],
                extrapolate: 'clamp',
              }),
backgroundColor: SCROLLOFFSET.interpolate({
                inputRange: [0, 200],
                outputRange: ['#61dafb', 'white'],
                extrapolate: 'clamp',
              }),
```

In the text We only need to animate the fontSize.

```
 fontSize: SCROLLOFFSET.interpolate({
                inputRange: [0, 200],
                outputRange: [24, 20],
                extrapolate: 'clamp',
              }),
```


### #4 That's it

Put some random code inside the scrollView and you are done.

Made with 💓 in GDL. 