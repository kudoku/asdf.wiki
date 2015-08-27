oop

Creating a class: 
	-contains both data and behavior of the object
	-Single responsibility 
	-Try asking the class a question ie. Mr. Gear, what is your ratio ^ vs what is your tire size
	-Remove and / or when describing responsibilities of a class

"How would you describe the responsibility of the Gear class? How about “Calculate the ratio between two toothed sprockets”? If this is true, the class, as it currently exists, does too much. Perhaps “Calculate the effect that a gear has on a bicycle”? Put this way, gear_inches is back on solid ground, but tire size is still quite shaky.
The class doesn’t feel right. Gear has more than one responsibility but it’s not obvious what should be done.”



Depend on behavior, not data

	-Behavior is captured in methods and invoked by sending messages.

 	-Separate data knowledge(array/hash structure)




<block>class RevealingReferences attr_reader :wheels def initialize(data)

@wheels = wheelify(data) end

def diameters wheels.collect {|wheel|

wheel.rim + (wheel.tire * 2)} end

        # ... now everyone can send rim/tire to wheel
Wheel = Struct.new(:rim, :tire) def wheelify(data)

data.collect {|cell| Wheel.new(cell[0], cell[1])}

end end
</block>

	

 





 