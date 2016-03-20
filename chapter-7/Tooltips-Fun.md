Hello everyone !

I am working with shoes for some time and really wanted to contribute! I am not a developer so I am not sure if my tips will come in handy but still here they are!

I am currently writing a small app which has 140 elements, each of which require description pop up which had to be presented next to the mouse pointer.

I tried a few things (most of them unsuccessful). At the end I reached the desired behavior with the code.
There is a hidden flow/stack named @menu. It appears where the mouse pointer is!

X and Y define the current element in array of arrays called @box, each box is 40x40 slot and may have image inside. The problem is that when empty no action should happen during interaction. When there is image there is also a hidden semi transparent bright hidden colour defined for the slot which brights the image when hovered (defined as array of arrays named @select ).

Another problem I stumbled upon is how to dynamically configure the the width and height of the @menu so the text fits. I figured out this by placing a formula which reconfigure the @menu parameters based on the length of the text (@description array).

At the end there is the toggle action which shows the pop up !

```ruby 
motion do |L, T|
		@move_left=L
		@move_top=T
    end

    def skillz  x, y    
		@box[x][y].hover do
			unless @select[x][y]==nil then 
				@menu.style width: 210+text.length/3, height: 90+(text.length/7)*3 
				menu_left=@move_left; menu_top=@move_top;
				if @move_left+@menu.width >= app.width+10 then menu_left=@move_left-@menu.width end
				if @move_top+@menu.height >= app.height+10 then menu_top=@move_top-@menu.height end
				@menu.move(menu_left, menu_top)
				@select[x][y].toggle;
				@menu.clear do 
					background rgb(80,100,120,0.8)
					border(ghostwhite, strokewidth: 2)
					para "#{@description[x][y]}", justify: true, align: "center", stroke: white
				end
				timer(0.1) { @menu.toggle }
			end		
		end	
		@box[x][y].leave {  unless @select[x][y]==nil then @select[x][y].toggle; @menu.toggle end }
    end 
 ```

I hope this is helpful! 
@dredknight
