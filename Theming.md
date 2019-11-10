There is no UI for modifying themes (yet), but you can set them up in the 
config file (`~/.config/codef00.com/edb.conf`) manually. Basically there is 
a "`[Theme]`" section which gets read on startup (a change will need a restart 
to take effect). In this section there are many settings that effect the look 
of the disassembly which looks like this:

	theme.<category>.<property>=<value>
  
Valid categories are:
  
	address
	alternating_byte
	arithmetic
	brackets
	comma
	comparison
	constant
	data
	data_xfer
	filling
	flow_ctrl
	function
	invalid_instruction
	logic
	non_printing_character
	operator
	prefix
	ptr
	register
	shift
	stack
	system
	taken_jump

	
Valid properties are:
  
	foreground
	background
	weight
	italic
	underline
  
## NOTES:
  
You may omit any property, which will yield the default value look for that property.
  
`foreground` and `background` are colors, this is a string which can be 
anything you can pass to a `QColor(const char *)` constructor. So, it can 
take named constants such as `"green"` or hex color codes like `"#00ff00"`, 
the special value, `"transparent"` is also allowed.  See the Qt documentation for 
the full details.
  
`weight` is on a scale of `0` to `99`. `50` being normal and `75` being bold.
  
`italic` and `underline` are typical boolean values.

Not all values respect all properties.  

## Example (this will give the default look):
  
	[Theme]
	theme.register.foreground=red
	theme.register.background=transparent
	theme.register.weight=75
	theme.register.italic=false
	theme.register.underline=false
	theme.constant.foreground=black
	theme.constant.background=transparent
	theme.constant.weight=50
	theme.constant.italic=false
	theme.constant.underline=false
	theme.ptr.foreground=darkGreen
	theme.ptr.background=transparent
	theme.ptr.weight=50
	theme.ptr.italic=false
	theme.ptr.underline=false
	theme.prefix.foreground=black
	theme.prefix.background=transparent
	theme.prefix.weight=75
	theme.prefix.italic=false
	theme.prefix.underline=false
	theme.flow_ctrl.foreground=blue
	theme.flow_ctrl.background=yellow
	theme.flow_ctrl.weight=50
	theme.flow_ctrl.italic=false
	theme.flow_ctrl.underline=false
	theme.function.foreground=blue
	theme.function.background=yellow
	theme.function.weight=50
	theme.function.italic=false
	theme.function.underline=false
	theme.stack.foreground=blue
	theme.stack.background=transparent
	theme.stack.weight=50
	theme.stack.italic=false
	theme.stack.underline=false
	theme.comparison.foreground=blue
	theme.comparison.background=transparent
	theme.comparison.weight=50
	theme.comparison.italic=false
	theme.comparison.underline=false
	theme.data_xfer.foreground=blue
	theme.data_xfer.background=transparent
	theme.data_xfer.weight=50
	theme.data_xfer.italic=false
	theme.data_xfer.underline=false
	theme.arithmetic.foreground=blue
	theme.arithmetic.background=transparent
	theme.arithmetic.weight=50
	theme.arithmetic.italic=false
	theme.arithmetic.underline=false
	theme.logic.foreground=blue
	theme.logic.background=transparent
	theme.logic.weight=50
	theme.logic.italic=false
	theme.logic.underline=false
	theme.shift.foreground=blue
	theme.shift.background=transparent
	theme.shift.weight=50
	theme.shift.italic=false
	theme.shift.underline=false
	theme.system.foreground=blue
	theme.system.background=transparent
	theme.system.weight=75
	theme.system.italic=false
	theme.system.underline=false

## Dark Theme (Thanks Кирилл Бабанов!)

		[Theme]
		theme.address.foreground=#ffcccb
		theme.alternating_byte.foreground=lightBlue
		theme.arithmetic.background=transparent
		theme.arithmetic.foreground=#00FF00
		theme.arithmetic.italic=false
		theme.arithmetic.underline=false
		theme.arithmetic.weight=50
		theme.brackets.foreground=#add8e6
		theme.comma.foreground=#add8e6
		theme.comparison.background=transparent
		theme.comparison.foreground=#00FF00
		theme.comparison.italic=false
		theme.comparison.underline=false
		theme.comparison.weight=50
		theme.constant.background=transparent
		theme.constant.foreground=#D7D7D7
		theme.constant.italic=false
		theme.constant.underline=false
		theme.constant.weight=50
		theme.data.foreground=#ffcccb
		theme.data_xfer.background=transparent
		theme.data_xfer.foreground=#00FF00
		theme.data_xfer.italic=false
		theme.data_xfer.underline=false
		theme.data_xfer.weight=50
		theme.filling.foreground=gray
		theme.flow_ctrl.background=transparent
		theme.flow_ctrl.foreground=#FFFF00
		theme.flow_ctrl.italic=false
		theme.flow_ctrl.underline=false
		theme.flow_ctrl.weight=50
		theme.function.background=transparent
		theme.function.foreground=#FFFF00
		theme.function.italic=false
		theme.function.underline=false
		theme.function.weight=50
		theme.invalid_instruction.foreground=#ffcccb
		theme.logic.background=transparent
		theme.logic.foreground=#00FF00
		theme.logic.italic=false
		theme.logic.underline=false
		theme.logic.weight=50
		theme.non_printing_character.foreground=pink
		theme.operator.foreground=#add8e6
		theme.prefix.background=transparent
		theme.prefix.foreground=green
		theme.prefix.italic=false
		theme.prefix.underline=false
		theme.prefix.weight=75
		theme.ptr.background=transparent
		theme.ptr.foreground=#FFFF00
		theme.ptr.italic=false
		theme.ptr.underline=false
		theme.ptr.weight=50
		theme.register.background=transparent
		theme.register.foreground=#00FFFF
		theme.register.italic=false
		theme.register.underline=false
		theme.register.weight=75
		theme.shift.background=transparent
		theme.shift.foreground=#00FF00
		theme.shift.italic=false
		theme.shift.underline=false
		theme.shift.weight=50
		theme.stack.background=transparent
		theme.stack.foreground=#00FF00
		theme.stack.italic=false
		theme.stack.underline=false
		theme.stack.weight=50
		theme.system.background=transparent
		theme.system.foreground=#00FF00
		theme.system.italic=false
		theme.system.underline=false
		theme.system.weight=75
		theme.taken_jump.foreground=green
