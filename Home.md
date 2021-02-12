Welcome to the resources wiki!

There aren't many ways to add math at all. Things like dollar signs don't work (you need a JavaScript-based renderer like MathJax to do that, but GitHub doesn't seem to be very inclined to add support for that), and neither does the RST `..math::` directive.

One way is to use https://jsfiddle.net/8ndx694g which is based on the method described at https://gist.github.com/a-rodin/fef3f543412d6e1ec5b6cf55bf197d7b. However, it produces ugly results.

<img src="https://render.githubusercontent.com/render/math?math=%5Cmathrm%7Bi%7D%5Chbar%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20t%7D%20%7C%5CPsi%5Crangle%20%3D%20%5Chat%7BH%7D%7C%5CPsi%5Crangle">

Another way is to manually generate an image and then upload it (very tedious).