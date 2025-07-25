<html>
<body>
<!--StartFragment--><h1>Harmonic Elbow Redesign</h1>
<p>Date: July 2oth, 2025</p>
<p>By: Isa Ramdath</p>
<h1>Summary:</h1>
<p>To integrate the new Laifual  FSN 20 and FSN 17 Harmonics, we must redesign the elbow and elbow roll joints to allow for zero backlash precise motion. Two candidate designs have been proposed:</p>
<ol>
<li>A traditional L type Elbow Design</li>
<li>A new Offset Elbow design</li>
</ol>
<p>The cost, weight and viability of each design will be discussed here.</p>
<h1>Background:</h1>
<p>The new Laifual FSN harmonic gearboxes are self constrained and possess input and output flanges with internal bearings, with the FSN 20 unit being able to withstand 91Nm of  axial bending moment. This lends to the opportunity to use these harmonics as our joints, eliminating the need for extra shafts and bearings.</p>
<p>There are two trains of thought with respect to the new elbow design being a design that closely aligns to the current elbow design that we already have experience with developing IK and piloting for, and have experience with constraining this system.</p>
<p>Alternatively, the offset method is relatively simple in mounting and results in a greater degree of joint motion but can lead to additional stresses due to axial bending stress.</p>
<h1>Designs:</h1>
<h2>Traditional L design:</h2>
<p>This design attaches the FSN20 harmonic gearbox to the Shoulder linkage CF tube using 1 CF forged linkage and a 3d printed mount that also allows for NEO V1 mounting and the 65<em>75</em>10mm bearing mounting. This design creates a loading profile on the shoulder similar to that of previous iterations, ie  no joint axis bending moments, but will require a total of 4 CF forged parts, taking a great deal of time to manufacture.</p>
<p>Also this design is vulnerable to twist along the elbow roll axis and splaying if the L plates that make up the elbow.</p>
<p><a href="https://lh7-rt.googleusercontent.com/docsz/AD_4nXeIHjrOW0-VWox1azn_mkIUcFN7gxUwWZkOZ3WaCFxw3MCpX17Hmxqh2MxZvdeQpUAsrJxdTszL1DBllcHAge8Jlu4Rs6tEEA_NmzkfQYb2M0T9zCtyjjgLmJqylo7c0gC1ahezBQ?key=dfzrbMTDWhK5BqCJX9YyOw"></a></p>
<h2>Offset elbow design:</h2>
<p>This design uses an L aluminum flange to attach the elbow roll FSN 17 assembly to the output flange of the FSN 20 elbow assembly, creating an offset in the process along the elbow joint axis. That latter point raises concerns as a new axis of loading is added to our system which we are unfamiliar with, but simplifies design and manufacturing immensely.</p>
<p><a href="https://lh7-rt.googleusercontent.com/docsz/AD_4nXeWLmIWvEbhzeWgGUvzyR7IzakY6ijq8NXnUU6JQaRJa3N7NVICaev1UFaXIusytqTL1XzN09hjt1AUbc5n_NU3lrr1S9vuPB8RWy_OHYbj1yMY8QR2FJf8RWZv4yLYfNgbRQGliA?key=dfzrbMTDWhK5BqCJX9YyOw"></a></p>
<p><a href="https://lh7-rt.googleusercontent.com/docsz/AD_4nXci4wq3lWT5xJPa51OR4cYBcjKQpkxwRiFeMuAMufpqYDpfFjHWivVwwCQqfaHpFNBrAOdfp_jPAHUSXzbh_jWbh3koXNmt5Lv8hA6TywTJYrzs6UAxkcsnKGqLSslv8nQxAYn1DQ?key=dfzrbMTDWhK5BqCJX9YyOw"></a></p>
<h1>Costs:</h1>
<h2><strong>Traditional Design:</strong></h2>

Item | Cost | Manufacturing time | Source
-- | -- | -- | --
FSN 20-120 | 235USD (Sponsor) |   | Laifual
FSN 17-120 | 225USD (Sponsor) |   | Laifual
657510 bearing | 22USD |   | AMAZON
Harmonic Output L plate | TBD | 2 weeks of member time | Vlad
Harmonic Input L plate | TBD | 2 weeks of member time | Vlad
Elbow U plate | TBD | 2 weeks of member time | Vlad
Motor mount Linkage | TBD | 2 weeks of member Time | Vlad
Totals | TBD | 2 Months of member time |  


<h1>Offset design mechanical testing:</h1>
<h3><strong>FSN 20 Bending Moment Test:</strong></h3>
<p>The traditional design will hold up to similar loading as our old system, however we are unsure if the Offset system can also do so. As covered in <a href="https://www.notion.so/Finding-Required-Joint-Torques-and-Bending-Moments-for-2025-2026-Arm-using-Arm-Sim-23bbd18d9e7580f89c18e080ce045d9a?pvs=21">[Finding Required Joint Torques and Bending Moments for 2025-2026 Arm using Arm Sim]</a>  for Scenario 3, the maximum bending torque experienced on any axis of the elbow joint is slightly above 80 Nm, which is in spec. For the FSN 20 harmonic gearbox which can handle a maximum axial bending load of 91Nm and such values were taken at 2X normal operational speed and at a distance of 60mm, when the actual offset is 48mm, with a max of 81Nm in bending torque being observed. At above normal speed and 48mm offset, the max observed bending torque was 55Nm.</p>
<p>This means our FSN 20 can handle this design.</p>
<p>Similarly, on the elbow roll axis, the maximum joint bending moment was found to be 55Nm with a sharp discontinuous flipping of direction, and 35Nm with more smooth direction alteration. Given that the FSN 17 can handle 64Nm of bending moment, such loads are acceptable also</p>
<h3><strong>Aluminum Part Static Simulations:</strong></h3>
<p>Each aluminum part was loaded with a 60Nm elbow joint torque, 10Nm Elbow roll torque and a 20kg drill loading force (In excess of normal arm operation) at the 48mm offset. The results are as follows:</p>
<p>&lt;aside&gt;
⚙</p>
<p><strong>L flange under 20kg  Parallel loading (max disp 0.13mm): Addendum: (10KG above max sci loading)</strong></p>
<p><a href="https://lh7-rt.googleusercontent.com/docsz/AD_4nXe6C-aMfQGKtcUCy78Swc3m05nbaut7ghMijt4nuXGrKrU5oqWwfkKkQVYq30EkuPM_Y41bitHCQLG1vj21Hfgx1q0VaysjZ9vwUL2-LqjEiIlRJU51XS2hoXcefJmN32uZOwmtMQ?key=dfzrbMTDWhK5BqCJX9YyOw"></a></p>
<p>&lt;/aside&gt;</p>
<p>&lt;aside&gt;
⚙</p>
<p><strong>L flange under Normal loading (max disp 0.082mm):</strong></p>
<p><a href="https://lh7-rt.googleusercontent.com/docsz/AD_4nXftCJVNZkB87Cd9yM7TRetCqsqR-P-2RFJ4uzbO2NTgNT-kifV1KiolK1DmERDE2mqGo9IkTzlwg-2NcarMQ2xsoi_eHnGrbfvRPvIFiLr1PLP2nAaEV7MGswanlOONVedjW0Cmyg?key=dfzrbMTDWhK5BqCJX9YyOw"></a></p>
<p>&lt;/aside&gt;</p>
<p>&lt;aside&gt;
⚙</p>
<p><strong>Motor Assembly results: (Max disp is 0.004624mm)</strong></p>
<p><a href="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcz024sK3z-4s0meEYLzKBCjm4UTVY4PqJg74k2E4IxGaffoGN_KjehhuJ123gOzJXIo-UMjggbQbJnk0SgEFhbt2mSCTbbsBLZu4se0lGm6D89HrGwVoPikElQGKR-HCHRmo8LHw?key=dfzrbMTDWhK5BqCJX9YyOw"></a></p>
<p>&lt;/aside&gt;</p>
<!-- notionvc: e0ea9bd9-4657-4520-b88f-3b252d9a6492 --><!--EndFragment-->
</body>
</html># Harmonic Elbow Redesign

Date: July 2oth, 2025

By: Isa Ramdath

# Summary:

To integrate the new Laifual  FSN 20 and FSN 17 Harmonics, we must redesign the elbow and elbow roll joints to allow for zero backlash precise motion. Two candidate designs have been proposed:

1. A traditional L type Elbow Design
2. A new Offset Elbow design

The cost, weight and viability of each design will be discussed here.

# Background:

The new Laifual FSN harmonic gearboxes are self constrained and possess input and output flanges with internal bearings, with the FSN 20 unit being able to withstand 91Nm of  axial bending moment. This lends to the opportunity to use these harmonics as our joints, eliminating the need for extra shafts and bearings.

There are two trains of thought with respect to the new elbow design being a design that closely aligns to the current elbow design that we already have experience with developing IK and piloting for, and have experience with constraining this system.

Alternatively, the offset method is relatively simple in mounting and results in a greater degree of joint motion but can lead to additional stresses due to axial bending stress.

# Designs:

## Traditional L design:

This design attaches the FSN20 harmonic gearbox to the Shoulder linkage CF tube using 1 CF forged linkage and a 3d printed mount that also allows for NEO V1 mounting and the 65*75*10mm bearing mounting. This design creates a loading profile on the shoulder similar to that of previous iterations, ie  no joint axis bending moments, but will require a total of 4 CF forged parts, taking a great deal of time to manufacture.

Also this design is vulnerable to twist along the elbow roll axis and splaying if the L plates that make up the elbow.

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeIHjrOW0-VWox1azn_mkIUcFN7gxUwWZkOZ3WaCFxw3MCpX17Hmxqh2MxZvdeQpUAsrJxdTszL1DBllcHAge8Jlu4Rs6tEEA_NmzkfQYb2M0T9zCtyjjgLmJqylo7c0gC1ahezBQ?key=dfzrbMTDWhK5BqCJX9YyOw)

## Offset elbow design:

This design uses an L aluminum flange to attach the elbow roll FSN 17 assembly to the output flange of the FSN 20 elbow assembly, creating an offset in the process along the elbow joint axis. That latter point raises concerns as a new axis of loading is added to our system which we are unfamiliar with, but simplifies design and manufacturing immensely.

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeWLmIWvEbhzeWgGUvzyR7IzakY6ijq8NXnUU6JQaRJa3N7NVICaev1UFaXIusytqTL1XzN09hjt1AUbc5n_NU3lrr1S9vuPB8RWy_OHYbj1yMY8QR2FJf8RWZv4yLYfNgbRQGliA?key=dfzrbMTDWhK5BqCJX9YyOw)

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXci4wq3lWT5xJPa51OR4cYBcjKQpkxwRiFeMuAMufpqYDpfFjHWivVwwCQqfaHpFNBrAOdfp_jPAHUSXzbh_jWbh3koXNmt5Lv8hA6TywTJYrzs6UAxkcsnKGqLSslv8nQxAYn1DQ?key=dfzrbMTDWhK5BqCJX9YyOw)

# Costs:

## **Traditional Design:**

| Item | Cost | Manufacturing time | Source |
| --- | --- | --- | --- |
| FSN 20-120 | 235USD (Sponsor) |  | Laifual |
| FSN 17-120 | 225USD (Sponsor) |  | Laifual |
| 65*75*10 bearing | 22USD |  | [[AMAZON](https://www.amazon.ca/HiPicco-6813-2RS-Groove-Bearings-Pre-Lubricated/dp/B0CRLFQKDG/ref=sr_1_8?crid=170NFCHU6W5BH&dib=eyJ2IjoiMSJ9.81CnxDMOgTYz9nwrHqZ4BCtLMREePbAPGhgs1dVO5kP2TLHPgzqKBlO5OHAriRGTWY9uhs8oNVBEVKUnreaxcSmxl4qlm55b01hQ2E1LbapaBoEALH7bYRk5uI-yAoXMc28ENfavXcwTyUCbE8ARkFGEX5oWpAWy6OT262OLCciG1H3S5I_bC29RDui29f0ttnjDDaMMtQtXbYrX78bvajm3Q5uZLzKSRacDQHxQbnptEn1rDcSCsj7JMAHoYjMF_eBLKQjjiE4IAbwC3g0i5__SUkxCnD7qVGZ1Ei6a36I.OmKuLWKnB2IEUgsPEMo8FC-MxZsfrQMsu5ZeL4EtkN0&dib_tag=se&keywords=65mm%2Bid%2Bbearing&qid=1752868757&sprefix=65mm%2Bid%2Bbearing%2Caps%2C186&sr=8-8&th=1)](https://www.amazon.ca/HiPicco-6813-2RS-Groove-Bearings-Pre-Lubricated/dp/B0CRLFQKDG/ref=sr_1_8?crid=170NFCHU6W5BH&dib=eyJ2IjoiMSJ9.81CnxDMOgTYz9nwrHqZ4BCtLMREePbAPGhgs1dVO5kP2TLHPgzqKBlO5OHAriRGTWY9uhs8oNVBEVKUnreaxcSmxl4qlm55b01hQ2E1LbapaBoEALH7bYRk5uI-yAoXMc28ENfavXcwTyUCbE8ARkFGEX5oWpAWy6OT262OLCciG1H3S5I_bC29RDui29f0ttnjDDaMMtQtXbYrX78bvajm3Q5uZLzKSRacDQHxQbnptEn1rDcSCsj7JMAHoYjMF_eBLKQjjiE4IAbwC3g0i5__SUkxCnD7qVGZ1Ei6a36I.OmKuLWKnB2IEUgsPEMo8FC-MxZsfrQMsu5ZeL4EtkN0&dib_tag=se&keywords=65mm%2Bid%2Bbearing&qid=1752868757&sprefix=65mm%2Bid%2Bbearing%2Caps%2C186&sr=8-8&th=1) |
| Harmonic Output L plate | TBD | 2 weeks of member time | Vlad |
| Harmonic Input L plate | TBD | 2 weeks of member time | Vlad |
| Elbow U plate | TBD | 2 weeks of member time | Vlad |
| Motor mount Linkage | TBD | 2 weeks of member Time | Vlad |
| Totals | TBD | 2 Months of member time |  |

## **Offset design:**

| Item | Cost | Manufacturing time | Source |
| --- | --- | --- | --- |
| FSN 20-120 | 235USD (Sponsor) |  | Laifual |
| FSN 17-120 | 225USD(Sponsor) |  | Laifual |
| L flange | 150 USD (Free from comp. budget) | 8 days lead time | Protocase |
| 2X Motor mounting Plate Machined | 75 USD each | 22 days lead time | Misumi |
| Or CF Motor mounting | TBD | 2 Weeks of member time | Vlad |
| Total | 300$ or Tbd | 1 month lead time or 2 weeks member time |  |

# Offset design mechanical testing:

### **FSN 20 Bending Moment Test:**

The traditional design will hold up to similar loading as our old system, however we are unsure if the Offset system can also do so. As covered in [[[Finding Required Joint Torques and Bending Moments for 2025-2026 Arm using Arm Sim]](https://www.notion.so/Finding-Required-Joint-Torques-and-Bending-Moments-for-2025-2026-Arm-using-Arm-Sim-23bbd18d9e7580f89c18e080ce045d9a?pvs=21)](https://www.notion.so/Finding-Required-Joint-Torques-and-Bending-Moments-for-2025-2026-Arm-using-Arm-Sim-23bbd18d9e7580f89c18e080ce045d9a?pvs=21)  for Scenario 3, the maximum bending torque experienced on any axis of the elbow joint is slightly above 80 Nm, which is in spec. For the FSN 20 harmonic gearbox which can handle a maximum axial bending load of 91Nm and such values were taken at 2X normal operational speed and at a distance of 60mm, when the actual offset is 48mm, with a max of 81Nm in bending torque being observed. At above normal speed and 48mm offset, the max observed bending torque was 55Nm.

This means our FSN 20 can handle this design.

Similarly, on the elbow roll axis, the maximum joint bending moment was found to be 55Nm with a sharp discontinuous flipping of direction, and 35Nm with more smooth direction alteration. Given that the FSN 17 can handle 64Nm of bending moment, such loads are acceptable also

### **Aluminum Part Static Simulations:**

Each aluminum part was loaded with a 60Nm elbow joint torque, 10Nm Elbow roll torque and a 20kg drill loading force (In excess of normal arm operation) at the 48mm offset. The results are as follows:

<aside>
⚙

**L flange under 20kg  Parallel loading (max disp 0.13mm): Addendum: (10KG above max sci loading)**

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXe6C-aMfQGKtcUCy78Swc3m05nbaut7ghMijt4nuXGrKrU5oqWwfkKkQVYq30EkuPM_Y41bitHCQLG1vj21Hfgx1q0VaysjZ9vwUL2-LqjEiIlRJU51XS2hoXcefJmN32uZOwmtMQ?key=dfzrbMTDWhK5BqCJX9YyOw)

</aside>

<aside>
⚙

**L flange under Normal loading (max disp 0.082mm):**

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXftCJVNZkB87Cd9yM7TRetCqsqR-P-2RFJ4uzbO2NTgNT-kifV1KiolK1DmERDE2mqGo9IkTzlwg-2NcarMQ2xsoi_eHnGrbfvRPvIFiLr1PLP2nAaEV7MGswanlOONVedjW0Cmyg?key=dfzrbMTDWhK5BqCJX9YyOw)

</aside>

<aside>
⚙

**Motor Assembly results: (Max disp is 0.004624mm)**

[](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcz024sK3z-4s0meEYLzKBCjm4UTVY4PqJg74k2E4IxGaffoGN_KjehhuJ123gOzJXIo-UMjggbQbJnk0SgEFhbt2mSCTbbsBLZu4se0lGm6D89HrGwVoPikElQGKR-HCHRmo8LHw?key=dfzrbMTDWhK5BqCJX9YyOw)

</aside>