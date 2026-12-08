# Hardware V2.0

I would revise the board to make assembly and testing easier before changing the display features. During assembly I damaged D3 pad 2 and restored the connection with a jumper to R9 pad 2. Both pads are on the same LED net. In a second revision, I would review the D3 footprint for a larger solderable annulus and provide an accessible point on the LED net. That would give me a place to probe the signal and an easier repair point if a pad were damaged again.

I also blew two 250 mA input fuses by shorting pads while probing. I would place the power test points farther from adjacent exposed conductors and provide a ground point that accepts a clip. That would let me measure the input and regulated rails while holding only one probe. The fuse performed its protection role, so I would focus the redesign on probe access and keep the specified fuse ratings.

I would agree on a common 1×8 connector, pin order, and cable orientation with the team before finalizing J1–J3. My layout used 2×4 connectors while my teammates used 1×8. For J7, I would check that the intended connector and its mate appear in the purchase request before releasing the order. The connector omission caused the assembly problem.

We defined the UART format before integration, but people interpreted it differently. I would add a small working sender example and expected output for each message type. For a first integration test, I would use the examples to send known readings to each display port and check the LCD before connecting live sensor code.
