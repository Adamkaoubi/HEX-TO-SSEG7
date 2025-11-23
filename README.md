# 🔢 Seven Segment Display Controller (VHDL)

**4-Digit Multiplexed Seven-Segment Display Driver for FPGA**

---

## 📋 Overview

This VHDL module drives a **4-digit seven-segment display** with multiplexing, designed for Basys3/Nexys FPGA boards.

---

## ⚙️ Features

✅ **4-digit display** - Multiplexed at ~1 kHz  
✅ **Hexadecimal support** - Displays 0-9, A-F  
✅ **Decimal points** - Individual control per digit  
✅ **Clock divider** - Built-in refresh timing  
✅ **Common anode** - Compatible with standard boards  

---

## 📐 Interface

```vhdl
entity sseg is
    port(
        clk, reset : in std_logic;
        dp_in      : in std_logic_vector(3 downto 0);   -- Decimal points
        hex3, hex2, hex1, hex0 : in std_logic_vector(3 downto 0); -- Digits (4-bit hex)
        an  : out std_logic_vector(3 downto 0);         -- Anode control
        seg : out std_logic_vector(0 to 7)              -- Segments (a-g + dp)
    );
end sseg;
```

### Ports

| Port | Direction | Description |
|------|-----------|-------------|
| `clk` | in | System clock (typically 100 MHz) |
| `reset` | in | Active-low reset |
| `hex3..hex0` | in | 4-bit hex values for each digit |
| `dp_in` | in | Decimal point enable (1=on) |
| `an` | out | Digit enable (active-low) |
| `seg` | out | Segment pattern (a-g + dp) |

---

## 🔄 How It Works

### 1. **Clock Divider**
- 20-bit counter divides input clock
- Creates ~1 kHz refresh rate (flicker-free)

### 2. **Multiplexing**
```
Time:  0-250µs  250-500µs  500-750µs  750-1000µs
Digit:   [0]       [1]        [2]         [3]
```

### 3. **Hex Decoding**
```
Input: 0x3     Output: "1111001"
         ___
        |   |   (digit "3" pattern)
         ‾‾‾
        |   |
         ‾‾‾
```

---

## 🚀 Quick Start

### Example: Display "1234"

```vhdl
signal dp : std_logic_vector(3 downto 0) := "0000";  -- No decimal points

display: entity work.sseg
    port map(
        clk => clk,
        reset => reset,
        hex3 => "0001",  -- "1"
        hex2 => "0010",  -- "2"
        hex1 => "0011",  -- "3"
        hex0 => "0100",  -- "4"
        dp_in => dp,
        an => an,
        seg => seg
    );
```

**Result:** Displays `1234` on the 7-segment display

---

## 🔧 Constraints (Basys3 Example)

```tcl
# Clock
set_property PACKAGE_PIN W5 [get_ports clk]
set_property IOSTANDARD LVCMOS33 [get_ports clk]

# Reset (button)
set_property PACKAGE_PIN U18 [get_ports reset]
set_property IOSTANDARD LVCMOS33 [get_ports reset]

# Anodes
set_property PACKAGE_PIN U2 [get_ports {an[0]}]
set_property PACKAGE_PIN U4 [get_ports {an[1]}]
set_property PACKAGE_PIN V4 [get_ports {an[2]}]
set_property PACKAGE_PIN W4 [get_ports {an[3]}]

# Segments (a-g + dp)
set_property PACKAGE_PIN W7 [get_ports {seg[0]}]
set_property PACKAGE_PIN W6 [get_ports {seg[1]}]
set_property PACKAGE_PIN U8 [get_ports {seg[2]}]
set_property PACKAGE_PIN V8 [get_ports {seg[3]}]
set_property PACKAGE_PIN U5 [get_ports {seg[4]}]
set_property PACKAGE_PIN V5 [get_ports {seg[5]}]
set_property PACKAGE_PIN U7 [get_ports {seg[6]}]
set_property PACKAGE_PIN V7 [get_ports {seg[7]}]

set_property IOSTANDARD LVCMOS33 [get_ports {an[*]}]
set_property IOSTANDARD LVCMOS33 [get_ports {seg[*]}]
```

---

## 📊 Timing

| Parameter | Value |
|-----------|-------|
| **Refresh Rate** | ~1 kHz (1 ms per cycle) |
| **Per-Digit Time** | ~250 µs |
| **Clock Divider** | 2^20 (1,048,576) |
| **Input Clock** | 100 MHz (typical) |

---

## 🎯 Use Cases

- ✅ **Counter display** - Show 0-9999
- ✅ **Hex viewer** - Display memory addresses
- ✅ **Temperature** - Show sensor readings (with decimal point)
- ✅ **Score display** - Game scores
- ✅ **Debug output** - Show internal values

---

## 📝 Example Projects

### 1. Binary Counter
```vhdl
signal counter : unsigned(15 downto 0) := (others => '0');

process(clk)
begin
    if rising_edge(clk) then
        counter <= counter + 1;
    end if;
end process;

hex3 <= std_logic_vector(counter(15 downto 12));
hex2 <= std_logic_vector(counter(11 downto 8));
hex1 <= std_logic_vector(counter(7 downto 4));
hex0 <= std_logic_vector(counter(3 downto 0));
```

### 2. Temperature Display (12.5°C)
```vhdl
hex3 <= "0001";  -- "1"
hex2 <= "0010";  -- "2"
hex1 <= "0101";  -- "5"
hex0 <= "1100";  -- "C"
dp_in <= "0100"; -- Decimal point after digit 2
```
**Result:** `12.5C`

---

## 🐛 Known Issues

1. **"0013" typo** - Line 68 should be `"0011"` (fixed below)

```vhdl
-- Fixed line:
"1111001" when "0011",  -- 3
```

---

## 📄 License

MIT License

---

## 👤 Author

**adamkaoubi-dot**  
*November 2025*

---

**⭐ Simple, effective, ready to use!**
