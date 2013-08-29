**Why can't I set hue in range like regular cfdg program 0..360?**

We would like to support this, but there's a bug to fix, in the meantime to set hue in range 0..1.0, use:-
```ruby
setColorMode(HSB, 1.0)
```
The in shape rule you could set hue as follows:-
```
hue: 60 / 360.0
```