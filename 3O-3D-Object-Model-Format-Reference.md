3O [[CAR|CAR CARacter Animation Model Format Reference]] [[Home]]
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

case CHASM_FORMAT_3O:
{
        dst.car         = (car_header*)NULL;
        dst.c3o         = (c3o_header*)dst.data;
        dst.tw          = 64;
        dst.th          = dst.c3o->th;
        dst.tdim        = dst.th * dst.tw;
        dst.tdata       = dst.data + sizeof(c3o_header);
        dst.pal         = settings.pal;
        dst.trgba       = tpal2rgba(dst.tdata, dst.tdim, dst.pal);
        dst.anim_frames = (i16x3*)(dst.tdata + dst.tdim);
        break;
}

```