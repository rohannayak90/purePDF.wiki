https://code.google.com/p/purepdf/wiki/AdvancedGradients

##Practical guide for creating gradients 
<a href="https://code.google.com/p/purepdf/wiki/AdvancedGradients"> Original Wiki Link. </a>

###Introduction
In this example you can see how to create multiple gradient colors ( with more than 2 colors ).

But let's say you want to recreate the same gradient ( with a custom matrix and rotation ) applied to a custom sprite with it's own custom matrix.

This is the effect you want to reproduce:

<img src"http://www.sephiroth.it/purepdf/assets/images/gradient.png"/>

And this is the code we have in Flash for this sprite and gradient:

sprite_rotation = radians(15);   // degree * ( Math.PI / 180 );
fill_rotation = radians(30);

fill_rect = new Rectangle( 0, 0, 100, 100 );
gradient_matrix = new Matrix();

sprite = new Sprite();
var target: Graphics = sprite.graphics;

colors = [ 0xFF0000, 0x0000FF, 0x00FF00 ];
alphas = [ 1, 1, 1 ];
ratios = [ 0, 127, 255 ];
gradient_matrix.createGradientBox( fill_rect.width, fill_rect.height, fill_rotation, fill_rect.left, fill_rect.top );
                        
target.beginGradientFill( GradientType.LINEAR, colors, alphas, ratios, gradient_matrix );
target.moveTo( 0, 0 );
target.lineTo( 100, 0 );
target.lineTo( 100, 100 );
target.lineTo( 0, 100 );
target.endFill();

var sprite_matrix: Matrix = new Matrix();
sprite_matrix.translate( -50, -50 );
sprite_matrix.rotate( sprite_rotation );
sprite_matrix.translate( 300, 300 );
sprite.transform.matrix = sprite_matrix;