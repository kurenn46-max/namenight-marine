# GOLD audit — HOLD
Device report 5/5 saved separately. R2 blob 75da9d4deded232009877d740f6549f2c6614953.
{
  "expiry": true,
  "exactMissing": true,
  "zero": true,
  "extraWaveRequest": true,
  "dateRace": true,
  "waveExpiry": true
}
Blocking: fixed-time wind path still starts legacy wave request in Promise.all (contrary to intended stagger); date selection does not immediately invalidate in-flight wind response during 350ms debounce; expired wave removed but no automatic renewal on stationary view. Attribution visible but provider-specific terms not independently verified. R1 recovery branch created. No root promotion. Live failure/recovery untested.