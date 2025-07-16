[[3O|3O 3D Object Model Format Reference]] CAR [[Home]]

```c
typedef struct {
	struct animap {
		u16 model[20];
		u16 sub_model[6][2];
	} anims;
	struct gsnd {
		u16 id[3];
	} gsnd;
	struct sfx {
		u16 len[8];
		u16 vol[8];
	} sfx;
	face   faces[400];
	i16x3  overt[256];
	i16x3  rvert[256];
	i16x3 shvert[256];
	i16x2 scvert[256];
	u16        vcount;
	u16        fcount;
	u16            th;
} car_header;
```