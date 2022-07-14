### Visualizing with D3
We visualize every feature model with the D3 library. D3 is a powerful drawing JavaScript library. It makes it easy to create graphics from raw data (in our case big XML files). On top of normal D3 we use D3-Flextree as an addition to provide a better support for trees, as feature models are nothing different. We draw the tree incrementally and do not load all the graphic entities for a better performance in every browser (< 5ms for ~18000 nodes, 5MB). The rest of the non-initial entities can be shown by uncollapsing the individual tree nodes. This approach is not only taken due to performance reasons, but also as working with large-scale feature models is not feasible.

### Benefits of choosing SVG over canvas
We chose SVG instead of canvas, as working with the canvas makes it harder to manipulate the tree on the fly. The HTML canvas is nothing more than a pile of pixels, which does not preserve any type of the coherent structure of the tree. The performance benefits a canvas may yield are insignificant due to the need of not showing the complete tree at any time.

### How the models are parsed
The models are contained inside XML files on the server. If a model is chosen through the websites interface, the XML will be downloaded via fetch. Thereafter it is parsed on the client side to JSON with a recursive JavaScript approach (< 100ms for ~18000 nodes, 5MB). It is then displayed with D3. 
