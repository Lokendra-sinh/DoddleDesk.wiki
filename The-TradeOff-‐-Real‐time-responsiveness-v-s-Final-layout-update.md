# Resizing based on scale factor

This is the most simple and basic approach to redraw the entire canvas when user resize the window or the canvas dimensions. Canvas bitmaps buffers are cleared whenever there is an attempt to change its dimensions. Therefore, with every resizing we need to manually get involved and redraw the content on canvas.

The basic approach is to simply store the original canvas dimensions when the component gets mounted and on further resize events, calculate the new width and height ratio or the scaling factor for width and height and simply scale all the canvas elements and then redraw the entire canvas. 

To avoid unnecessary frequent resizing and scaling of the elements, we can throttle the resize event with an appropriate limit this will reduce the amount of calculations and redrawing of the canvas.

But throttling introduces a jumpiness or chopiness while redrawing the elements on canvas as you can see in below capture.

[DoddleDesk_ThrottleResize.webm](https://github.com/Lokendra-sinh/DoddleDesk/assets/138028282/a2c321f3-aa3a-4145-a4a3-53655b2ce415)

A better option is to use Debuncing here, as it can reduce the number of calls to our resize function and also here we are kind of making a trade-off between the real-time responsive feeling v/s the final layout update.

Debounced version:

[DoddleDesk_DebouncedResize.webm](https://github.com/Lokendra-sinh/DoddleDesk/assets/138028282/8a771ec8-1c2a-4b33-9bcb-2dd23e4ef42b)
