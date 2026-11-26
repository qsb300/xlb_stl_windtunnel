# xlb_stl_windtunnel

Colab notebook: GPU lattice-Boltzmann ([XLB](https://github.com/Autodesk/XLB)) wind tunnel for your own STL.

- Upload an STL, align it to the wind (axis mapping, optional PCA) and check the preview.
- Tunnel follows the XLB `flow_past_sphere_3d` geometry (parabolic inlet, no-slip walls, D3Q19 BGK).
- Settings validated on a sphere at Re = 100: Cd within about -5% to +6% of the published 1.09, reported as a range from two reference-speed normalisations.
- Only the sphere at Re ~100 is validated. Other shapes and higher Re are not; use for comparing design variants.

Open `xlb_stl_windtunnel.ipynb` in Colab with a GPU runtime (T4 is enough at the default resolution, ~15 min per run).
