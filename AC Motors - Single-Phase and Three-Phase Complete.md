**Most Commonly Used Motor Circuits**

**Main Circuit Elements**

Before looking at each circuit, it helps to know the elements that appear in all of them. For each one, the definition, function, schematic symbol (IEC standard), and a drawing of its real appearance are given.

| **Element** | **Definition** | **Function** | **Schematic symbol** | **Real image** |
|:--:|----|----|----|----|
| **Thermal-magnetic circuit breaker (Q)** | Automatic switch with two protections: thermal (overloads) and magnetic (short circuits). It is identified by the letter Q; its terminals are 1-2, 3-4, 5-6. | Protects the installation and the motor by automatically opening the circuit on an overload or short circuit. It also allows the circuit to be manually isolated. | ![](media/image1.png){width="1.0236220472440944in" height="1.0236220472440944in"} | ![](media/image2.png){width="1.0236220472440944in" height="1.0236220472440944in"} |
| **Contactor (KM)** | Switch operated remotely by an electromagnet (coil A1-A2). It has power contacts (1-2, 3-4, 5-6) and auxiliary contacts. | Connects and disconnects the motor supply on a command from the control circuit, using a control current much smaller than the power current. | ![](media/image3.png){width="1.0236220472440944in" height="1.0236220472440944in"} | ![](media/image4.png){width="1.0236220472440944in" height="1.0236220472440944in"} |
| **Thermal relay (F)** | Protection device with bimetallic strips that deform with the heat of the current. It has power poles and an NC auxiliary contact 95-96 (and NO 97-98). | Protects the motor against prolonged overloads: when it trips, it opens contact 95-96 in the control circuit, the contactor drops out, and the motor stops. It is reset with the RESET button. | ![](media/image5.png){width="1.0236220472440944in" height="1.0236220472440944in"} | ![](media/image6.png){width="1.0236220472440944in" height="1.0236220472440944in"} |
| **Pushbuttons (S)** | Manual control devices with spring return. The stop button (S0) is normally closed (11-12) and the start button (S1) is normally open (13-14). | They give the stop and start commands to the control circuit. When released, they return to their rest position. | ![](media/image7.png){width="1.0236220472440944in" height="1.0236220472440944in"} | ![](media/image8.png){width="1.0236220472440944in" height="1.0236220472440944in"} |
| **Auxiliary contacts (13-14 NO / 21-22 NC)** | Low-current contacts that are actuated together with the contactor. NO: open at rest; NC: closed at rest. | They provide latching (keeping the contactor energized after the pushbutton is released), interlocking between contactors, and signaling. | ![](media/image9.png){width="1.0236220472440944in" height="1.0236220472440944in"} | ![](media/image10.png){width="1.0236220472440944in" height="1.0236220472440944in"} |
| **Timer (KT)** | Delay relay: its contacts change state after an adjustable time has elapsed since the coil is energized (on-delay). | Controls times: for example, the change from star to delta or the duration of direct current injection in braking. | ![](media/image11.png){width="1.0236220472440944in" height="1.0236220472440944in"} | ![](media/image12.png){width="1.0236220472440944in" height="1.0236220472440944in"} |
| **Three-position selector switch (I -- 0 -- II)** | Rotary switch that holds the selected position. Positions: I, 0 (off), and II. | Allows selecting the operating mode, for example manual (I), off (0), or automatic (II). | ![](media/image13.png){width="1.0236220472440944in" height="1.0236220472440944in"} | ![](media/image14.png){width="1.0236220472440944in" height="1.0236220472440944in"} |
| **Transformer (T)** | Static machine that changes the value of an alternating voltage by electromagnetic induction between two windings (for example 220 V / 24 V). | Reduces the voltage to supply the control circuit or the direct current source for braking. | ![](media/image15.png){width="1.0236220472440944in" height="1.0236220472440944in"} | ![](media/image16.png){width="1.0236220472440944in" height="1.0236220472440944in"} |
| **Rectifier bridge** | Set of four diodes that converts alternating current (\~) into direct current (+ / −). | Provides the direct current that is injected into the stator during dynamic braking. | ![](media/image17.png){width="1.0236220472440944in" height="1.0236220472440944in"} | ![](media/image18.png){width="1.0236220472440944in" height="1.0236220472440944in"} |
| **Three-phase motor (M)** | Machine that converts electrical energy into motion. Its terminals are identified as U1, V1, W1 (starts) and U2, V2, W2 (ends). | Drives the mechanical load. Depending on the circuit, it is connected in star, in delta, or in other configurations. | ![](media/image19.png){width="1.0236220472440944in" height="1.0236220472440944in"} | ![](media/image20.png){width="1.0236220472440944in" height="1.0236220472440944in"} |
| **Pilot lamp (H)** | Low-power light indicator, with terminals X1-X2. | Indicates the circuit status: running, stopped, fault, etc. | ![](media/image21.png){width="1.0236220472440944in" height="1.0236220472440944in"} | ![](media/image22.png){width="1.0236220472440944in" height="1.0236220472440944in"} |

**\**

1.  **Direct Starting (Single-Phase and Three-Phase):**

    - **How it works:** The motor is connected directly to the mains through a contactor. It is the simplest method, but it causes a very high current peak at startup.

    - **Use:** Low-power motors

Direct starting is the simplest and most economical method for starting electric motors, applying rated voltage directly to the windings through a contactor. It is used on small motors or loads that tolerate high current peaks, which can be 5 to 8 times the rated current.

![](media/image23.png){width="2.46956583552056in" height="2.925347769028871in"}![](media/image24.png){width="3.9940080927384076in" height="2.7066327646544184in"}

Components and Operation

- Power: Circuit breaker (main switch), contactor, and thermal protection relay.

- Control: Start button (BA) and stop button (BP).

- Sequence: When \"Start\" is pressed, the contactor is energized and closes its main contacts, supplying the motor. \[[1](https://masam.cuautitlan.unam.mx/dycme/ce/arranque-directo/)\]

**\**

2.  **Three-Phase (3φ) Direct Starting**

Connection: Three phases (L1, L2, L3) pass through the circuit breaker, contactor, and thermal relay to the motor.

Application: Ideal for standard induction motors where the supply can handle the inrush current.

![](media/image25.jpeg){width="2.2391305774278214in" height="2.686956474190726in"} ![](media/image26.png){width="4.026087051618548in" height="2.492688101487314in"}

The circuit shown in the figure presents the power diagram, which consists of a circuit breaker, which is the main switch, followed by the contactor connected to the power terminals, and finally the thermal relay connected to the three-phase motor. In the control diagram section, there is the stop button labeled BP, then the start button labeled BA, the normally closed auxiliary contact of the thermal relay labeled F, and finally the connection of the contactor control coil KM.

The logical control sequence is as follows,

1.- When the start button BA is pressed, the contactor coil KM is energized.

2.- The contactor coil KM is energized and closes its normally open (NO) contacts, allowing power to flow through the power circuit.

3.- The motor is energized and begins to turn and, in this basic circuit, it will do so only while the BA button is being pressed; when it is released, or when the stop button BP is pressed, the motor stops.

Note: The start button BA can be replaced by a switch that keeps the motor on without needing to hold it pressed. If the auxiliary latching contact (KM1 13-14 in parallel with the start pushbutton) is added, as in the diagram \"Direct starting: power and control diagram\", the motor keeps running when the pushbutton is released.

This is the most basic control circuit for starting a three-phase motor.

![](media/image27.png){width="6.299212598425197in" height="4.448857174103237in"}

*Direct starting: power and control diagram (S0 = stop BP, S1 = start BA).*

![](media/image28.png){width="5.6in" height="5.0615923009623796in"}

*Direct starting: actual wiring of the power and control circuits in a single diagram (Q1, KM1 and F1 are the same devices in both circuits; S0 = stop BP, S1 = start BA).*

**\**

3.  **Single-Phase Direct Starting**

![](media/image29.png){width="3.4260870516185475in" height="1.9142869641294837in"} ![](media/image30.png){width="3.452174103237095in" height="2.486081583552056in"}

- Connection: Phase and neutral pass through the same protection and control components as the three-phase circuit, suited to the single-phase voltage.

- Difference: Requires a start/run capacitor in split-phase motors, and the current is usually higher than in three-phase motors for the same power.

**Main Components**

- **Power Circuit: Connects the supply line (Phase and Neutral) to the motor**.

  - Circuit Breaker/Thermal-Magnetic Switch (Q1): General protection against short circuits.

  - Contactor (KM1): Acts as the main switch that allows or cuts the flow of power.

  - Thermal Relay (F1): Protects the motor against prolonged overloads.

- **Control Circuit: Controls the activation of the contactor.**

  - Stop Pushbutton (NC): Stops operation.

  - Start Pushbutton (NO): Initiates starting.

  - Auxiliary Contact (Latching): Keeps the contactor closed once the start pushbutton is released.

**\**

**Operation**

Activation: When the start pushbutton is pressed, the contactor coil is energized.

Latching: The auxiliary contact of the contactor closes, keeping the coil energized even after the pushbutton is released.

Power Closing: The main contacts of the contactor close, allowing current to flow directly to the single-phase motor.

Stopping: When the stop pushbutton is pressed or the thermal relay trips due to overload, the current to the coil is interrupted and the motor stops.

4.  **Star starting**

Star (Y) Connection: The end terminals (W2, U2, and V2) are bridged together, and the supply is applied to the start terminals (U1, V1, W1). This reduces the voltage across each coil by a factor of √3, decreasing the torque and the current.

![](media/image31.png){width="6.299212598425197in" height="3.0933300524934384in"}

*Star (Y) connection: winding diagram and actual connection in the terminal box.*

**\**

5.  **Delta starting**

Delta (Δ) Connection: Vertical jumpers are made joining the start of one coil to the end of the next (U1-W2, V1-U2, W1-V2). Here each coil receives the full line voltage, allowing the motor to deliver its rated power.

![](media/image32.png){width="4.219653324584427in" height="2.0721292650918635in"}

*Delta (Δ) connection: winding diagram and actual connection in the terminal box.*

6.  **Star-Delta Starting (Three-Phase):**

Star-delta starting is a method used to reduce the starting current of a three-phase motor (which can be up to 6 times the rated current) by initially supplying it at a lower voltage.

How it works: The motor starts in \"Star\" configuration (drawing 1/3 of the usual current) and, after a few seconds, a timer switches it to \"Delta\" to operate at full power.

Use: Large motors, so as not to overload the electrical network at startup.

![No hay ninguna descripción de la foto disponible.](media/image33.jpeg){width="2.1518985126859143in" height="3.2277121609798773in"}

Wiring diagram of the star-delta starter for a three-phase motor. The image shows a realistic diagram of the star-delta (Y-Δ) starting system connection, used to reduce the starting current of a three-phase induction motor. It includes key components such as the three-phase main switch, the main contactor, the star and delta contactors, the thermal overload relay, the terminal blocks, and the three-phase motor. The wiring connects these components to achieve the automatic change from star to delta configuration after starting.

![](media/image24.png){width="3.423611111111111in" height="2.320090769903762in"}![](media/image34.png){width="4.694444444444445in" height="2.6590977690288713in"}

![](media/image35.png){width="4.701388888888889in" height="2.6147867454068243in"} **\**

![](media/image36.png){width="5.511811023622047in" height="4.579186351706037in"}

*Star-delta starting: control diagram (KM1 line, KM2 star, KM3 delta, KT1 timer).*

**\**

7.  **Reversing Circuit:**

    - **How it works:**

In three-phase motors: Two contactors are used that swap two of the three phases.

![](media/image37.png){width="5.4518514873140855in" height="3.001124234470691in"}

*Three-phase reversing: power and control diagram (KM2 swaps L2 and L3).*

![](media/image38.png){width="5.088888888888889in" height="4.919259623797025in"}

*Three-phase reversing: actual wiring of the power and control circuits in a single diagram (KM1, KM2 and F1 are the same devices in both circuits; S0 stop, S1/S2 start, interlocking by NC contacts 21-22).*

In single-phase motors: The connection of the auxiliary winding (the capacitor winding) is reversed.

![](media/image39.png){width="6.299212598425197in" height="3.52455927384077in"}

*Single-phase reversing: power diagram (auxiliary winding reversal) and control diagram.*

![](media/image40.png){width="5.9in" height="6.3425in"}

*Single-phase reversing: actual wiring of the power and control circuits in a single diagram (KM1 and KM2 swap the ends of the auxiliary winding with capacitor; same control logic as in three-phase).*

Use: Garage doors, elevators, or conveyor belts. \[[1](https://www.facebook.com/groups/2164135067200809/posts/4198005873813708/), [2](https://equipmake.com/es/base-de-conocimientos/motor-de-induccion-electromagnetica/), [3](https://www.facebook.com/100076360658998/posts/diagrama-de-un-motor-inversi%C3%B3n-de-giroelectricidaddomiciliaria-motores-motor-ele/564944659394218/)\]

System overview:

The system makes it possible to control two electric motors (one three-phase and one two-phase) using two contactors (KM1 and KM2), each with its own protective thermal-magnetic breaker and a manual or automatic control selector.

- ![🔋](media/image41.png){width="0.16527777777777777in" height="0.16527777777777777in"}**Main components:**

Thermal-magnetic breakers (protections):

Thermal-magnetic breaker Q1 (32A): protects the circuit of contactor KM1 (three-phase motor).

Thermal-magnetic breaker Q2 (25A): protects the circuit of contactor KM2 (two-phase motor).

Control thermal-magnetic breaker: protects the control circuit (controls and time clock).

Three-position selectors (I -- 0 -- II): They allow choosing between manual mode (I), off (0), or automatic mode (II). They control the activation of contactors KM1 and KM2.

Time clock (time switch):Allows the motors to be switched on and off automatically according to a set schedule.It is connected in the control section to activate the contactors automatically at the desired times.

Contactors (KM1 and KM2):

KM1: activates the three-phase motor (supplied with three phases R, S, T).

KM2: activates the two-phase motor (supplied with two phases).

Both contactors receive their activation signal from the control circuit (clock or selector).

Motors: Three-phase motor: connected to the three phases through contactor KM1.

Two-phase motor: connected through contactor KM2.

- **Operation:**

Manual Mode (position I):

The operator can switch the motors on or off directly from the selector. The time clock does not intervene.

Automatic Mode (position II):

The time clock controls the activation of the contactors according to the set schedule. The motors will switch on and off automatically.

Off Mode (position 0):

Both motors remain deactivated.

![✅](media/image42.png){width="0.16527777777777777in" height="0.16527777777777777in"}Advantages of the system:

It allows combining manual and automatic control. It protects the motors through thermal-magnetic breakers and contactors. It makes it easy to program operation using a time clock. It is suitable for industrial systems where motors with different types of supply (three-phase and two-phase) must be alternated. In summary, this circuit is an electrical control system that makes it possible to handle two motors with different types of supply (three-phase and two-phase), offering flexibility and protection in both manual and automatic operation.

![](media/image43.png){width="5.118110236220472in" height="3.5965102799650044in"}![No hay ninguna descripción de la foto disponible.](media/image44.jpeg){width="4.533333333333333in" height="4.198966535433071in"}

*Electrical diagram of the two motors with I--0--II selectors and time clock.*

> **\**

8.  **DC Injection Braking:**

How it works: When the motor is switched off, direct current is injected into the stator coils. This creates a fixed magnetic field that stops the rotor quickly.

Use: Emergency or cutting machinery that must stop dead for safety reasons.

Braking a three-phase motor by **direct current (DC) injection** consists of disconnecting the alternating current (AC) supply and immediately applying a low-value direct voltage to the stator windings.

This process generates a **fixed magnetic field** that is stationary in the air gap. When the rotor (which is still turning by inertia) cuts the lines of this magnetic field, an electromotive force is induced that creates rotor currents. The interaction between these currents and the fixed magnetic field produces a **braking torque** that stops the motor quickly and smoothly. Injection voltage: A DC voltage significantly lower than the rated AC voltage is normally used (sometimes up to 10 times lower), determined by the resistance of the windings to avoid damage. Time control: It is crucial to use a timer to cut the DC injection once the motor stops, thus avoiding overheating of the coils. Adjustable braking torque: The torque can be regulated by varying the magnitude of the injected direct current.

![Frenado por Inyección de Corriente Continua.](media/image45.jpeg){width="6.496527777777778in" height="3.779166666666667in"}

*Operation of direct current injection braking*

In this braking procedure, the **stator is supplied with direct current** once we have stopped the three-phase supply to the motor. Due to the direct current injection in **the stator, a fixed magnetic field appears in the motor air gap**, which induces an electromotive force (emf) in the rotor conductors if the rotor is moving. The rotor currents due to these emfs combine with the magnetic field to produce a torque that tries to prevent flux variations in the rotor winding. Therefore, this torque tries to keep the rotor from moving (so that the rotor conductors do not \"see\" a varying magnetic field), and it is thus a braking torque.

The reason it is called **dynamic braking** is that the asynchronous machine supplied with direct current behaves like a synchronous generator whose field winding -supplied with direct current- is located in the stator and whose armature is located in the rotor and is short-circuited. It would be the same operating principle as direct current injection braking.

In the following image we can see the two possibilities for connecting the direct current supply to the motor. The circuit that has been built uses the first connection shown.

![Esquema conexiones de frenado de corriente continua motor trifasico](media/image46.jpeg){width="5.354166666666667in" height="4.722222222222222in"}

*Power diagram*

Here is the power circuit with the typical elements of a direct start, to which we add the protection for the step-down AC transformer and then the voltage source that applies the direct current to the stator. In the power diagram we can see the elements that work at high voltage.

![Esquema de potencia frenado motor por inyección de corriente continua](media/image47.jpeg){width="5.381944444444445in" height="5.791666666666667in"}

![](media/image48.png){width="6.3in" height="5.775in"}

*DC injection braking: actual wiring of the power and control circuits in a single diagram (KM1 run, KM2 braking, KT1 timer), connected as in the power and control schematics above.*

*Control diagram*

In the following image we can see the control diagram, which is what is known as hard-wired logic. In the diagram we can see the elements that work at a lower or safety voltage, usually 24V. In this case it is with single-phase voltage at 220V.

![Esquema de control frenado motor por inyección de corriente continua](media/image49.jpeg){width="4.479166666666667in" height="3.5589140419947505in"}

**\**

9.  **Two-speed motor (Dahlander):**

How it works: The Dahlander motor has a single winding per phase with an intermediate tap (six terminals: 1U, 1V, 1W, 2U, 2V, 2W). Depending on how they are connected, the number of pole pairs changes and, with it, the speed, in a 2:1 ratio. It is controlled with three contactors: KM1 (low speed), KM2 (high speed), and KM3 (bridge of terminals 1U-1V-1W).

Low speed (delta): KM1 connects L1, L2, and L3 to terminals 1U, 1V, and 1W, and terminals 2U, 2V, and 2W are left free. The motor runs at the lower speed.

High speed (double star): KM2 connects L1, L2, and L3 to terminals 2U, 2V, and 2W, and KM3 short-circuits terminals 1U, 1V, and 1W. The motor runs at twice the speed.

Control: S1 starts at low speed and S2 at high speed; S0 stops the motor. KM1 and KM2 are interlocked with each other through their normally closed contacts (21-22) so that they are never active at the same time, and KM3 is supplied in parallel with KM2. To change from one speed to the other, the motor must be stopped first (or a timer added).

Use: Fans, pumps, compressors, conveyor belts, and machine tools that need two fixed speeds.

![](media/image50.png){width="3.1134678477690287in" height="2.6814818460192478in"}![](media/image51.png){width="3.162962598425197in" height="2.741492782152231in"}

*Dahlander motor: power diagram.*

*Dahlander motor: control diagram.*

![](media/image52.png){width="6.3in" height="6.39545384951881in"}

*Dahlander motor: actual wiring of the power and control circuits in a single diagram (KM1 low speed, KM2 high speed, KM3 bridge of 1U-1V-1W; F1/F2 thermal relays).*

![](media/image53.png){width="4.0555008748906385in" height="2.0in"}

*Dahlander motor: actual wiring in the terminal box (low and high speed).*

**\**

10. **Three-phase asynchronous motor: construction, slip, and nameplate:**

How it works: The three-phase induction motor, also called an asynchronous motor, is today the most widely used electric motor in industrial applications, especially the squirrel-cage rotor type. It consists of a fixed stator, with a three-phase winding supplied by the three-phase mains, and a rotating rotor. There is no electrical connection between the stator and the rotor: the rotor currents are induced from the stator across the air gap.

![](media/image54.png){width="4.921259842519685in" height="2.261119860017498in"}

*Asynchronous motor: stator, rotor, fan (cooling flow), and squirrel-cage rotor.*

Slip: The rotor cannot turn at the synchronous speed of the stator poles. Slip is the difference between the synchronous speed and the rotor speed, expressed in %. In a motor at full load it is usually between 3 % and 8 %.

Synchronous speed: n_sinc = 60·f / p (f = mains frequency in Hz and p = pole pairs). With f = 50 Hz and p = 2, n = 1500 rpm.

Nameplate: It lists the rated data of the motor. In the example of this topic: three-phase motor (3\~), Δ/Y connection for 400/690 V with 29/17 A, duty S1, power 15 kW, cos φ = 0.85, 1430 rpm at 50 Hz, insulation class F, and IP 54 protection (standard IEC 34-1 / VDE 0530). Comparing 1430 rpm with the synchronous speed of 1500 rpm gives a slip of (1500 − 1430)/1500 ≈ 4.7 %, within the usual range.

![](media/image55.png){width="4.724409448818897in" height="2.1607764654418196in"}

*Nameplate of an asynchronous motor and the synchronous speed formula.*

**\**

11. **Terminal board and star / delta connection:**

How it works: The motor terminal box allows the windings to be connected in star or delta with jumpers between terminals U1, V1, W1 (top) and W2, U2, V2 (bottom). It is always supplied with L1, L2, and L3 at U1, V1, and W1.

**Star (Y):** line voltage U_LN = √3 · U_W and line current I_LN = I_W (the three ends are joined with a horizontal jumper).

**Delta (Δ):** line voltage U_LN = U_W and line current I_LN = √3 · I_W (vertical jumpers between the two rows of terminals).

![](media/image56.png){width="5.511811023622047in" height="2.7559055118110236in"}

*Terminal board: star and delta connection, with the voltage and current relationships.*

**\**

12. **Direct starting: protection with thermal relay or motor protection switch:**

Use: This is the easiest case and is used mainly with small power ratings (up to about 2.2 kW): the three-phase motor is connected directly to the mains voltage, normally through an electromechanical contactor. With a network of fixed voltage and frequency, the speed of the asynchronous motor lies only slightly below the synchronous speed.

**With thermal relay:** protection is distributed among fuses or thermal-magnetic breaker, contactor (KM1), and thermal relay (F2).

**With motor protection switch:** a single device (Q11) integrates the thermal relay and a current sensor that acts on short circuits, and it is complemented by the contactor (Q12).

![](media/image57.png){width="5.511811023622047in" height="2.7700382764654417in"}

*Direct starting with thermal relay (left) and with motor protection switch (right).*

13. **Star-delta starting: switching criterion:**

How it works: This is the best-known and most widely used variant. The principle consists of starting the motor with the windings connected in star at the mains voltage. The speed stabilizes when the motor torque and the load torque balance, normally between 75 and 85 % of rated speed. At that moment the windings are connected in delta and the motor performs according to its rated characteristics. The power circuit uses three contactors (line, star, and delta) and the thermal protection relay.

14. **Soft starter:**

How it works: The motor is supplied during energization by a progressive rise in voltage, which allows a jerk-free start and reduces the current peak. The progressive rise of the output voltage can be controlled with the acceleration ramp, with the current limit value, or with both parameters at once. The torque graph shows the start with kick start, the ramp-up, and the ramp-down, as well as the chopped output voltage of one of the phases.

Use: Production lines, for example conveyor belts (reference model: Danfoss MCD100).

![](media/image58.png){width="5.511811023622047in" height="2.004294619422572in"}

*Soft starter: single-phase output voltage (thyristor control) and torque graph of the Danfoss MCD100.*

Physical circuit (actual wiring): The power path runs mains → Q1 → starter → motor. The three phases (L1, L2, L3) enter through the thermal-magnetic breaker Q1 and reach the starter input terminals (1/L1, 3/L2, 5/L3). From the output terminals (2/T1, 4/T2, 6/T3) the motor is supplied directly at U1, V1, and W1, with the terminal board in delta for 400 V. Earth (PE) goes to the starter terminal and to the motor terminal.

**Inside the starter:** each phase has a module with two thyristors (SCRs) in antiparallel mounted on an aluminum heat sink. A current transformer measures the output current, and the control board fires the thyristor gates according to the ramp and current limit set with the front-panel potentiometers (Ramp, I lim.).

**Bypass (KM2):** a contactor joins each L input to its T output, in parallel with the thyristors. Its coil (A1-A2) is supplied through the starter\'s TOR relay (terminals 13-14), which closes when the ramp ends. From that moment the current flows through the KM2 contacts and the thyristors do not heat up in continuous running.

**Control:** Q2 (control thermal-magnetic breaker) provides 230 V to the starter control supply (A1 = phase, A2 = neutral). Selector S1 (run / stop) takes the phase to the START input and COM goes to neutral: with S1 closed the motor starts with a ramp and when it is opened the motor stops.

**Protection:** Q1 protects against short circuits; overload is monitored by the starter\'s own electronics, so an external thermal relay is normally not needed.

![](media/image59.png){width="7.244093394575678in" height="6.772834645669291in"}

*Soft starter: actual wiring of power and control, with the inside of the unit shown (indicative diagram; terminal numbering and control voltage vary by manufacturer).*

**\**

15. **Frequency converter (drive):**

How it works: It converts the constant voltage and frequency of the supply mains into a direct voltage. From that, it generates for the three-phase motor a new three-phase supply with variable voltage and variable frequency, thereby controlling the motor speed. It consists of four blocks:

**1. Rectifier:** converts the AC mains voltage into DC.

**2. DC intermediate circuit:** stores and filters the voltage (capacitor).

**3. IGBT inverter:** generates the new three-phase supply of variable voltage and frequency.

**4. Control / regulation circuit:** controls the inverter. It can incorporate an integrated positioner.

![](media/image60.png){width="4.724409448818897in" height="2.721259842519685in"}

*Block diagram of a frequency converter.*

Physical circuit (actual wiring): The power path runs mains → Q1 → drive → motor. The three phases enter through Q1 to the drive terminals L1/R, L2/S, and L3/T. Terminals U/T1, V/T2, and W/T3 supply the motor (terminal board in delta, 400 V) with a three-phase supply of variable voltage and frequency. This output must not be switched with contactors while the drive is running.

**Inside the drive:** the six-diode rectifier bridge converts the mains voltage into DC; the electrolytic capacitors of the DC bus smooth and store it; the six-IGBT inverter converts it into a three-phase supply of variable voltage and frequency; and the control board, with the gate drivers, controls the IGBTs according to the setpoint and the programmed ramps. The keypad shows the output frequency and allows run, stop, and settings.

**Motor cable:** shielded (three phases plus PE), fixed to the drive\'s EMC plate with a 360° clamp. The shield is grounded at both ends, drive and motor, to limit electromagnetic interference. The cable PE runs from the drive\'s PE terminal to the motor\'s.

**Braking resistor (optional):** connected to terminals PA/+ and PB. It dissipates as heat the energy the motor returns when braking rapidly, preventing overvoltage on the DC bus.

**Control terminals:** +24 V supplies the digital inputs. Pushbutton S1 takes +24 V to DI1 (forward run) and S2 to DI2 (reverse run). The 10 kΩ potentiometer P1 is connected to +10 V, AI1 (wiper), and AGND and sets the speed reference (0-10 V). RO1A and RO1C are a voltage-free output relay, for example to signal running or fault.

**Protection:** Q1 protects the input; motor overload is monitored by the drive itself based on the programmed rated current.

![](media/image61.png){width="7.244093394575678in" height="6.9744914698162725in"}

*Frequency converter: actual wiring of power and control, with the inside of the unit shown (indicative diagram; terminal numbering varies by manufacturer).*

**\**

16. **Brushless servomotor (synchronous motor):**

How it works: It is a motor synchronous with the supply frequency, capable of developing high torques (up to 3 or 4 times its rated torque) transiently to oppose any effort that tries to pull it out of synchronism. It is called brushless because it has no brushes, which distinguishes it from its predecessors, the DC-supplied servomotors. Compared with a squirrel-cage asynchronous motor of the same torque and speed, its inertia is substantially lower.

Use: High torques and low inertias are highly valued in robot motion control, because they allow fast accelerations and decelerations and precise position control at high speeds.

17. **Selection of the AC motor and its control (example of an end-of-line installation):**

Criterion: In an automatic end-of-line installation (random-order material reception, deposition in trays, case packing, and palletizing), each motor is justified by the function it performs:

<table>
<colgroup>
<col style="width: 16%" />
<col style="width: 38%" />
<col style="width: 45%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Station</strong></th>
<th style="text-align: center;"><strong>Motor</strong></th>
<th style="text-align: center;"><strong>Motor type and control</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">1st station</td>
<td>M1: infeed conveyor<br />
M2: tray shifter<br />
M3, M4, M5: delta robot</td>
<td>Asynchronous + drive<br />
Asynchronous + drive<br />
Brushless servomotors + integrated positioner</td>
</tr>
<tr>
<td style="text-align: center;">2nd station</td>
<td>M6: tray infeed conveyor<br />
M7: filled-case outfeed conveyor<br />
M8, M9, M10: SCARA robot</td>
<td>Asynchronous + soft starter<br />
Asynchronous + soft starter<br />
Brushless servomotors + integrated positioner</td>
</tr>
<tr>
<td style="text-align: center;">3rd station</td>
<td>M11: infeed conveyor<br />
M12, M13: X-Y axes of the Cartesian robot<br />
M14: Z axis<br />
M15: wrist orientation<br />
M16: pallet outfeed rollers</td>
<td>Asynchronous + drive<br />
Brushless servomotor + integrated positioner, or asynchronous + drive<br />
Brushless servomotor + integrated positioner<br />
Brushless servomotor + integrated positioner<br />
Asynchronous + soft starter</td>
</tr>
</tbody>
</table>

Summary of criteria: asynchronous with drive when the speed of a conveyor or shifter must be regulated; asynchronous with soft starter when a soft start and stop at fixed speed is enough; brushless servomotor with positioner on robot axes, where position accuracy and dynamic response are required.

Source of this extension: notes from Topic 6 \"Selection of Mechanisms and Motors\" (Robot Design and Simulation, Master\'s in Automation and Robotics, University of Alicante).
