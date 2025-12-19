# Welcome to the aminoheartz wiki!

## The idea
**It is possible to actually hear the sound of a protein!**

***


**_Anything that vibrates makes a sound_**. So, in the case of proteins, every single amino acid (aa) bond is vibrating, but at such a high frequency that humans can not hear it (protein bonds vibrate in the infrared, Terahertz,  spectrum). **AminoHeartz** takes these natural vibrations and shifts them down approximately 30 octaves. This allows us to hear the actual physical resonance of the molecule, maintaining the harmonic relationships found in nature."


## Gettin' the Frequency

In Aminoheartz we selected 6 specific vibrational modes because they act as the sonic fingerprint of the protein structure. They are the most dominant and distinct peaks found in [Infrared Spectroscopy](https://en.wikipedia.org/wiki/Infrared_spectroscopy) covering the full functional spectrum of the molecule:

* Amide I & II: Represent the Protein Backbone (the skeleton common to all life).

* Aliphatic C-H: Represents the Hydrophobic Core (the density and 'body' of the protein).

* Polar O-H/N-H: Represents Solvent Interaction (how the protein communicates with water).

* Disulfide (S-S): Represents Covalent Stability (the rare, deep structural anchors).

* Ionic (Charged): Represents Electrostatic Tension (the electrical potential and salt bridges formed by charged residues).

So assesing the frequency for each of these bonds was crucial for our "protein hearing" goal.

This process consisted on three steps:

1. Experimental Data: Obtain the "Wavenumber" ($cm^{-1}$) from infrared spectroscopy.
2. Conversion to Actual Frequency: Use the speed of light to convert to Hertz ($Hz$).
3. Transposition ("Octave Shifting"): Divide by powers of 2 until reaching the audible range, maintaining the physical ratio.

### STEP 1: Obtain the "Wavenumber"
This information was captured from literature, mainly from [Barth, A. (2006)](https://pubmed.ncbi.nlm.nih.gov/17692815/) and [Krimm & Bandekar, 1986](https://pubmed.ncbi.nlm.nih.gov/3541539/).

### STEP 2: Conversion to Actual Frequency
According to Krimm & Bandekar the "Amida I" vibrates  typically at $1650 \text{ cm}^{-1}$
So we convert this to Terahertz using the following formula: 

 $f = \nu \cdot c$, where $\nu$ is the wavenumber and $c$ is the speed of light in cm/s ($2.9979 \times 10^{10}$).

$$1650 \text{ cm}^{-1} \times 2.9979 \times 10^{10} \text{ cm/s} \approx 49,465,000,000,000 \text{ Hz} \quad (\approx 49.5 \text{ THz})$$

So far we have this beautiful idea that "_Amida I_" vibrates at a amazing $$\approx 49.5 \text{ THz}$$, nevertheless we know that humans are incapable to hear anything beyond 20KHz (or below 20Hz), therefore it is necessary to  "transport" that frequency to something we humans
can hear. It is necessary to shift down that frequency a $$X$$ number of octaves until we reach the human hearing landscape.

In Aminoheartz we shifted down the "_Amida I_" bond until it reached exactly 330Hz (which corresponds to a E4), so it could be positioned in the center of the Piano, making room for other bonds with higher and lower frequencies (i.e. Disulfide bond at ~123Hz).

The key question here was **_How many times do I have to divide 49.5 THz in half so I reach 330 Hertz_**?

### Finding nemo
Since a musical octave corresponds to a ratio 2:1 we use the base-2 logarithm formula:

$$n = \log_2 \left( \frac{Original\_Frequency}{Target\_Frequency} \right)$$

Which in our case is:

$$n = \log_2 \left( \frac{49,465,350,000,000}{330} \right)$$

$$n = \log_2 (149,895,000,000)$$

$$n \approx \mathbf{37.12}$$

So we have to **shift down the _Amida I_ bond frequency 37.12 octaves** to make it audible (dividing it by $2^n)$.
Nevertheless such division does not land exactly in 330Hz, so we chose a factor of $n \approx 37.19$ to "land" the fundamental frequency on the comfortable E4, near 330 Hz:

$$49.5 \text{ THz} \div 2^{37.19} \approx \mathbf{330.0 \text{ Hz}}$$

Following this same idea we ended up with the following table:

| Chemical Bond | Physical Origin (Vibration) | Typical IR Frequency | Real Frequency (THz) | Audible Frequency | Musical Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Amide I** | $C=O$ Stretching | $1650 \text{ cm}^{-1}$ | $49.46 \text{ THz}$ | $330.0 \text{ Hz}$ | E4 |
| **Amide II** | $N-H$ Bending | $1555 \text{ cm}^{-1}$ | $46.62 \text{ THz}$ | $311.1 \text{ Hz}$ | D#4 |
| **Aliphatic** | $C-H$ Stretching | $2935 \text{ cm}^{-1}$ | $88.00 \text{ THz}$ | $587.3 \text{ Hz}$ | D5 |
| **Polar** | $N-H / O-H$ Stretching | $3295 \text{ cm}^{-1}$ | $98.80 \text{ THz}$ | $659.2 \text{ Hz}$ | E5 |
| **Disulfide Bond**| $S-S$ Stretching | $510 \text{ cm}^{-1}$ | $15.29 \text{ THz}$ | $123.4 \text{ Hz}$ | B2 |

We think that together these five components create a balanced audio mix—spanning from deep bass to high-frequency harmonics—that could reflect the molecule's physical reality.

## A real life example
Let's take the human insulin protein sequence as example. The following is the FASTA sequence as downloaded from the Uniprot database:

```
>sp|P01308|INS_HUMAN Insulin OS=Homo sapiens OX=9606 GN=INS PE=1 SV=1
MALWMRLLPLLALLALWGPDPAAAFVNQHLCGSHLVEALYLVCGERGFFYTPKTRREAED
LQVGQVELGGGPGAGSLQPLALEGSLQKRGIVEQCCTSICSLYQLENYCN
```

The following table describes the characteristic "_Bonds Profile_" for this particular sequence:

```
=================================================================
BOND / VIBRATION     | FREQ (Hz) | NOTE   | INTENSITY
-----------------------------------------------------------------
Amide_I (C=O)        | 330.0     | E 4    | 1.000 ████████████████████
Amide_II (N-H)       | 311.1     | D# 4   | 1.000 ████████████████████
C-H Aliphatic        | 587.3     | D 5    | 0.782 ███████████████
O-H/N-H (Polar)      | 659.2     | E 5    | 0.309 ██████
Disulfide Bridge     | 123.4     | B 2    | 0.027 
Ionic (Charged)      | 1400.0    | F 6    | 0.345 ██████
=================================================================

```
### The Intensity column

The last column (INTENSITY) depicts how many specific bonds  are found in this protein.

* **Amida I and II**: As expected Amida I and II reach 100% since all aa bond in this way. So this is gonna be "constant" for any protein. Therefore it becomes the "base" sound and constitutes the body and somehow the "fundamental" chord's note.
Things are slightly different for other bond types and somehow these would configure the "distinctive" sound for each protein.

* **C-H Aliphatic**: tell us how hydrophobic the protein is. The number in the intensity column indicates how dense the protein is and give us mid range vibrations (around 500Hz, when down scaled).

* **O-H/N-H Polar**:tell us how hydrophilic the protein is. These bonds tend to be in a higher range of vibration and therefore in this case as the proportion is only the 25% the sound will be darker.

* **Disulfide bond**: disulfide bridges act as 'staples' to maintain the 3D structure. They only occur between Cysteines. As we see in the table these are rare in the sequence (2.7%) and the frequency is low (123 Hz) so this constitutes the "subwoofer" part of the sequence sound.

In this case, the Intensity column acts as a "Fader" in a console and give us the idea on, proportionally, how much of a
particular note will be put in the "mix" (chord) for the protein.

## Ok good! but how does it sound?

Ok the quick answer is: :musical_note:[like this](https://github.com/ampinzonv/aminoheartz/raw/refs/heads/main/examples/insuline.mp3)

But wait!!! it is necessary to get into some details.
What you just listened is the "raw" frequency of all bonds at the same time, you can think on it as a "Chord" where several
notes sound at the same time.

**Aminoheartz** has a interesting option (-w, --window) where you can  slide along the aminoacid chain and listen one by one each of the bouds. The following audio is the sound of the same insuline but this time using a sliding window (-w) of "1" so you will
listen one by one every bond in the protein.

:musical_note:[Insuline, bond by bond](https://github.com/ampinzonv/aminoheartz/blob/main/examples/insuline-sw1.mp3)





## But this sounds boring!
Don't blame me please!!! blame nature, god I don't know. 

Nevertheless Aminoheartz has a interesting option to output a MIDI file
so you can use your favorite DAW and assign whatever instrument you want to each bond type, like this:


![alt](https://github.com/ampinzonv/aminoheartz/blob/main/img/logic.png)

Note that I have assigned different instruments to each bond type according to its frequency. I mean lower frequencies are assigned to instruments that better reflect that particular tone (like double bass for Disulfide Bridges).

Moreover note that volumes are not randomly assigned but are assigned according to their "intensity". For this I used +6Db for 1.0 intensity (because my DAW: "Logic" has this upper limit in the faders) and then assigned the volumes proportionally using this formula (I used a factor of 20 because we are dealing with amplitude/voltage, not power):

$$\text{dB} = 20 \times \log_{10}(\text{Intensity}) + 6.0$$

Therefore for the particular case of this insuline sequence:

```
>sp|P01308|INS_HUMAN Insulin OS=Homo sapiens OX=9606 GN=INS PE=1 SV=1
MALWMRLLPLLALLALWGPDPAAAFVNQHLCGSHLVEALYLVCGERGFFYTPKTRREAED
LQVGQVELGGGPGAGSLQPLALEGSLQKRGIVEQCCTSICSLYQLENYCN
```


 as obtained from Uniprot, which has the following bonds profile:

```
=================================================================
BOND / VIBRATION     | FREQ (Hz) | NOTE   | INTENSITY
-----------------------------------------------------------------
Amide_I (C=O)        | 330.0     | E 4    | 1.000 ████████████████████
Amide_II (N-H)       | 311.1     | D# 4   | 1.000 ████████████████████
C-H Aliphatic        | 587.3     | D 5    | 0.782 ███████████████
O-H/N-H (Polar)      | 659.2     | E 5    | 0.309 ██████
Disulfide Bridge     | 123.4     | B 2    | 0.027 
Ionic (Charged)      | 1400.0    | F 6    | 0.345 ██████
=================================================================

```

We obtain the following Fader level intensity for each track:


Script Intensity | Calculation (Logarithmic) | Fader Level (dB) | Sonic Role / Perception
-- | -- | -- | --
1.000 | $20 \log(1.0) + 6$ | +6.00 dB | Core Structure (Lead). The primary "skeleton" of the sound. Always audible.
0.782 | $20 \log(0.782) + 6$ | +3.86 dB | High Density. Very strong presence. Almost as loud as the core.
0.345 | $20 \log(0.345) + 6$ | -3.24 dB | Mid-Ground. Clearly audible but sits behind the main structure. Supporting layer.
0.255 | $20 \log(0.309) + 6$ | -4.20 dB | Background. Textural layer. Provides width without competing for attention.
0.027 | $20 \log(0.027) + 6$ | -25.37 dB | Subtle Detail / Air. Very faint. Only perceived during silence or as a "shimmer".


And this is how it sounds assign in the instruments to each track:

:musical_note:
[Insuline, bond by bond with instruments](https://github.com/ampinzonv/aminoheartz/raw/refs/heads/main/examples/insuline-logic.mp3)


Hope it helps! :)
