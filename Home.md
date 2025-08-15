I am working with Storyline 360. It is a software for e-learnings with a web base structure. I want to enhanced the base functions available natively.
I am trying to work with GSAP to implement a zoom in and zoom out triggers as well as a panning one. There are 6 triggers. 2 for zoom in and zoom out and 4 for the different panning directions.
The objectives of the function and the code are :
- The user will be able to zoom to a set point and scale on the background image
- The user will then be able to pan in 4 directions to access the full image, once at the time only. They need to finish one input (left for example) before being able to pan in another direction.
- Each pan should be of approximatively 100px, when the distance to the border of the image is less than 100px then the pan should go to the maximum distance available
- The image needs to match the border of the viewport. Meaning that when panning in one direction the image should never allow for the base layer to be seen
- When zooming out all elements will revert to the original origin. The user can only zoom out when the zoom in is completed. He can't zoom out when a panning is in motion.
- On top of the image there are different elements (as of now a hotspot, a highlight rectangle, a pointing hand), they need to keep their position on the background image when zooming and panning
- The code needs to be fully commented and explained
- The code needs to be easy to modify to adapt to different circumstances:
    - When the background image size changes
    - When elements are added or eliminated
    - When we zoom in a different spot
    - When we zoom in at a different scale
    - When we change the viewport size
