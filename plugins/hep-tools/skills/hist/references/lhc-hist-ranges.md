# Choosing Histogram Binning and Limits

Choose ranges from the selected sample, the physics definition, and the
resolution of the observable. Confirm the stored units before defining axes.

## Binning

Start coarse enough that populated bins have useful statistical precision.
Refine only where detector resolution and event counts support it. Preserve a
fixed binning before unblinding or comparing alternatives.

## Axis Limits

- Use the physical or selected domain for bounded variables such as angles or
  classifier outputs.
- Include sidebands when they are part of the analysis model.
- Decide explicitly how underflow and overflow enter yields.
- Prefer variable-width bins when resolution or population changes strongly,
  and label density-normalized plots accordingly.
