Sequential circuits are circuits contain state elements, such as registers or memories. Before we describe how to design sequential circuits in PyHCL, we first want to describe more details about registers in PyHCL. As we have described in section 5, the registers in PyHCL is based on the clock. The clock in pre-defined in PyHCL's base class `Module`. In PyHCL, there is no API similar to `always` in Verilog. All operations on a register is based on the clock. For example:

```Python
counter = RegInit(U.w(16(0)))
counter <<= counter + U(1)	# Increase in each clock cycle, positive edge
```

The addition to `counter` would execute every clock cycle, we could found out in the result Verilog code:

```Verilog
always @(posedge clock) begin
  if (reset) begin
    counter <= 16'h0;
  end else begin
    counter <= _T[15:0];	// _T is the sum of counter and unsigned register value 1
  end
end
```

In order that, when design a sequential circuit in PyHCL, users must have the idea of sequential model. Let's start with a simple example of a classic sequential circuits, a 4-bit shift register:

```Python
class ShiftReg(Module):
    io = IO(
        din=Input(U.w(1)),
        dout=Output(U.w(4))
    )

    rarray = [RegInit(U.w(1)(0)) for _ in range(4)]
    rarray[0] <<= io.din
    for i in range(0, 3):
        rarray[i+1] <<= rarray[i]

    io.dout <<= CatBits(*rarray)
```