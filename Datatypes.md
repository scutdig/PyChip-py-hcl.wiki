All circuit elements that defined in PyHCL have to specify their datatyps. The circuit elements supported by PyHCL will describe in details later in section 5. Now we just need to know some of them which are common to use, such as `Reg`, `Wire`, and I/O ports. 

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

The values could be decimal, octal, hexadecimal, and binarial in Python format. 





