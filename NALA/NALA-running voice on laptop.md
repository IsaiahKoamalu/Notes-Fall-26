
**Leave this running on first terminal:**
`ssh -N -L 8765:localhost:8765 iskobr@100.97.191.83`

**Run this on separate terminal:**
`uv run --extra satellite nala-satellite --server ws://localhost:8765 --token YL4apzANzI7bDs3Y --ptt
