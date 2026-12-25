# Calculate Slope Percentage

Slope percentage describes how steep a road, ramp, roof or hillside is by comparing its vertical rise with its horizontal run. A rise of 3 units over a run of 30 units is a 10% slope, a figure that engineers, builders, cyclists and walkers can all understand quickly. This small, dependency-free project explains the idea in plain language and includes a working calculator built with HTML, CSS and JavaScript. For a ready-to-use online version, try the [slope percentage calculator](https://percentagedecreasecalculator.com/slope-percentage-calculator/). It works instantly, shows the working clearly, and helps you plan driveways, paths, drainage falls and roof pitches without confusing percentages with degrees or guessing from a photograph.

## What it means

Slope percentage, also called gradient or grade, tells you how much height changes for every one hundred units of horizontal distance. A 10% slope rises 10 metres over 100 metres of horizontal travel, or 1 metre over 10 metres, because the ratio stays the same at any scale. A 100% slope rises one unit for every one unit across, which is a 45-degree angle, not a vertical wall. That surprises many people, because 100% sounds like the maximum, yet slopes can exceed 100% when the rise is greater than the run. Road signs in many countries use percentages because drivers can judge effort and braking more easily from a grade than from an angle. Builders use the same measure for ramps and roofs, while cyclists feel every extra percent in their legs. The sign can show direction: a positive value climbs in the direction of travel and a negative value descends, but the steepness is the size of the number either way.

## Calculator

The calculator in this repository asks for two numbers in the same unit: vertical rise and horizontal run. Enter a rise of 3 and a run of 30, press Calculate, and it returns 10%, with the division shown step by step. Metres, feet, inches or centimetres all work, provided both measurements use the same unit so the units cancel out. The run must be horizontal distance, not the longer distance measured along the sloping surface itself. If the run is zero, the slope is vertical and the percentage is undefined rather than a usable planning figure.

## The formula

The formula is slope percentage = (vertical rise / horizontal run) x 100. Divide the height change by the horizontal distance, then multiply by one hundred. For a rise of 3 over a run of 30, the ratio is 3 / 30 = 0.10, and 0.10 x 100 = 10%. To convert that ratio to an angle, use degrees = arctan(rise / run). The arctangent of 0.10 is about 5.7 degrees, so a 10% slope is much gentler than a 10-degree slope. Likewise, 100% means rise equals run, and arctan(1) = 45 degrees. Percentages and degrees grow together, but not in a straight line: doubling the percentage does not double the angle. Keep rise and run in the same unit, keep the run horizontal, and round only at the end, especially for long roads where small errors become large height differences.

## Examples

A garden path rising 3 metres over a horizontal run of 30 metres has a slope of 3 / 30 x 100 = 10%, or about 5.7 degrees, noticeable but manageable for most walkers. A road climbing 120 metres over 2,000 metres of horizontal distance has a grade of 120 / 2,000 x 100 = 6%, a sustained climb that lorries and cyclists will certainly feel. A roof section rising 2.4 metres over a 6-metre run gives 2.4 / 6 x 100 = 40%, roughly 21.8 degrees, steep enough to shed rain readily. A wheelchair ramp rising 0.5 metres over 10 metres is 5%, while the same rise over only 4 metres is 12.5%, showing why longer ramps are gentler and safer. Comparing examples like these is often more useful than memorising rules, because the same percentage behaves identically whether the units are metres or feet.

## How to use it

Open index.html in any modern browser, enter the vertical rise, enter the horizontal run in the same unit, and click Calculate. Measure the run on a plan, map or level line rather than pacing up the slope itself. For a road or path that changes steepness, calculate each section separately instead of averaging the whole route into one misleading figure. Note the result with its measurements, for example 3 over 30 equals 10%, so anyone checking your work can reproduce it. No data leaves your device.

## Common mistakes

The most common mistake is measuring the run along the slope instead of horizontally. The sloping distance is always longer, so using it understates the true percentage, especially on steep roofs and ramps. The second mistake is confusing percent with degrees: 10% is about 5.7 degrees, 100% is 45 degrees, and a vertical surface has no finite percentage at all. People also mix units, dividing metres by feet, which produces nonsense even though the arithmetic looks tidy. Averaging percentages from sections of different lengths is another trap; add total rise and total run first, then calculate. Finally, do not forget drainage and safety context. A slope that is mathematically correct may still be too steep for ice, wheelchairs, pushchairs or vehicles, so local standards matter as much as the number.

## FAQs

### Is a 100% slope vertical?

No. A 100% slope rises one unit for every one unit of horizontal run, which is a 45-degree angle. A vertical wall has zero run, so its slope percentage is undefined.

### How do I convert slope percentage to degrees?

Divide the percentage by 100 to get the ratio, then take the arctangent. A 10% slope has a ratio of 0.10, and arctan(0.10) is about 5.7 degrees.

### What is a steep road gradient?

Many main roads stay below about 6% to 8%. Grades above 10% feel very steep for cycling and heavy vehicles, and short ramps or driveways can be steeper still.

## Conclusion

Slope percentage turns rise and run into one practical measure of steepness. Divide the vertical rise by the horizontal run, multiply by one hundred, keep units consistent, and remember that 100% equals 45 degrees rather than a vertical wall. With careful horizontal measurements and worked examples, you can compare roads, ramps, roofs and paths confidently. Open the included calculator, enter your measurements, and check the working for yourself.
