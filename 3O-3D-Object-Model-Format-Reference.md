3O|3O 3D Object Model Format Reference [[CAR|CAR CARacter Animation Model Format Reference]] [[Home]]
```c
#pragma pack(push,1)
typedef struct {
        u16    vi[4];
        u16 uv[4][2];
        u16     next;
        u16  distant;
        u8     group;
        u8     flags;
        u16   uv_off;
} face;

typedef struct {
union
{ 
        struct { i16 x,y,z; };
        i16 xyz[3];
};
} i16x3;
 
typedef struct {
union   
{
        struct { i16 x,y; };
        i16 xy[2];
};
} i16x2;

typedef struct
{
	face   faces[400];
	i16x3  overt[256];
	i16x3  rvert[256];
	i16x3 shvert[256];
	i16x2 scvert[256];
	u16        vcount;
	u16        fcount;
	u16            th;
} c3o_header;
#pragma pack(pop,1)
```