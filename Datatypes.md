All circuit elements that defined in PyHCL have to specify their datatyps. The circuit elements supported by PyHCL will describe in details later in section 5. Now we just need to know some of them which are common to use, such as `Reg`, `Wire`, and I/O ports. 

## Basic DataTypes

The datatypes in PyHCL could be divided into two categories: the basic/grand datatypes and the composite types. The basic datatypes include unsigned integer, signed integer, and boolean. Corresponds to `U`, `S`, and  `Bool` respectively.  First we give some example of constant or literal values of those datatypes:

```python
U(1)	# 1-bit unsigend decimal value 1
U(0x126) # 12-bit unsigned hexadecimal value 0x126
U.w(4)(10) # 4-bit unsigned decimal value 10
S.w(16)(0x11) # 16-bit signed hexadecimal value 0x11
Bool(True)	# Boolean literal values True
```

There are two ways to specify a unsigned or signed integer literal values:

```python
U(12)	# without width
U.w(4)(12)	# with width 
```

In general, format of defined a unsigned or signed integer literal values is:

```python
U.w(<width>)(<values>)
```

The values could be decimal, octal, hexadecimal, and binarial in Python format. We give some examples that define several circuit elements using basic datatypes:

```python
s = Reg(U.w(16))	# 16-bit unsigned integer register
alt = Wire(S.w(32))	# 32-bit signed integer wire
cout = Output(Bool)	# Boolean output port
```

In PyHCL implementation, `Bool` is actually a 1-bit unsigned integer. For basic datatypes, unsigned integer and signed integer could not put together for operation, they must cast to the same datatype. We use `to_uint()` and `to_sint()` for casting:

```Python
S(12).to_uint()	# Cast signed integer to unsigned integer
U.w(4)(3).to_sint() # Cast signed integer to signed integer
s.to_sint()	# Cast unsigned integer register 's' to signed integer (see above)
```

Note that `Bool` is 1-bit unsigned integer, so it could directy operate with unsigned integers.

> In PyHCL library core, basic datatypes are call `cdatatype`. There is actually another `cdatatype` be defined in  PyHCL library, which is `Clock`. However, the `clock` and `reset` port of a module are pre-defined in based class, so we don't have to worry about how to use `Clock` type.







