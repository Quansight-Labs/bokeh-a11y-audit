# 6. Controls Inappropriate

## Test Type Performed

Controls are appropriate.

## Artifact Evaluated

[Plot tools](https://docs.bokeh.org/en/latest/docs/user_guide/interaction/tools.html#ug-interaction-tools). Specifically, evaluating the interface icons that are used to access the tools that are in the [scatter plot](https://quansight-labs.github.io/bokeh-a11y-audit/#_ts1723552414769).

## Results Summary

Plot tools pass for irrelevant functionality, when configured accurately by plot creators. For example, we chose the wheel zoom and panning. Users are not able to zoom so far out that they can lose the data and not easily be able to return.

This currently cannot be tested with SR because the tools cannot be accessed as buttons.

## Expected Behavior (Pass/Fail)

- _PASS_ - We would expect the tools functionality to match the analytical goals of the particular environment they are being used in.

## Image or Video of Failure

```{video} ../assets/plot-tools_controls-inappropriate_pass.mp4
:width: 100%
:playsinline:
```

A scatter plot is shown. The plot tool called "Wheel zoom" is selected. Using the mouse scroll wheel, the user is unable to zoom in too much or zoom out beyond the area covered by the data points. Then, the "Pan" tool is selected and the user is unable to pan beyond the data points using the mouse.

## Steps to Reproduce

Try to understand what the overall purpose of the visualization is, and then try to determine if the interactivity of the tools helps or assist with that purpose in any way.

## Guidelines and Standards Used

Controls are inappropriate [https://chartability.github.io/POUR-CAF/#**controlsareinappropriate**](https://chartability.github.io/POUR-CAF/#__controlsareinappropriate__)

## Related Evidence

See "Interactions are not forgivable."

## Known or Documented Issues

(If there is already a github issue created for this test or a related test, it will be listed here.)

## Technical Details

- Chrome Version 128.0.6613.85 (64-bit)
- Windows 11 Build 22631.3958

_Updated as of: December 30, 2026_

<!-- ## Notes

This is something I'm not sure fits anywhere above, but I wanted to explore the question of the scope of the plot tools. Is infinite zoom or panning needed? What contexts are those useful and how can we find balance between those and visualizations (like the scatter plot test environment) where there are finite data sets? -->
