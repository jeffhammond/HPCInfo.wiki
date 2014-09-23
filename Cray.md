# Systems

## XT

The Cray XT series used the Seastar interconnect and Portals 3 network API, which were designed in collaboration with Sandia National Laboratory to be efficient for [[MPI]] programs.  Seastar connects directly to the CPUs via HyperTransport, which limits the CPU sockets to those produced by AMD.

### Papers

* [Cray XT4: an early evaluation for petascale scientific simulation](http://dx.doi.org/10.1145/1362622.1362675)
* [The Cray XT4 and Seastar 3-D Torus Interconnect](http://research.google.com/pubs/archive/36896.pdf)
* [Jaguar: The World’s Most Powerful Computer](http://www.nccs.gov/wp-content/uploads/2010/01/Bland-Jaguar-Paper.pdf)

## XE

The Cray XE series introduced the Gemini interconnect, which has much better support for one-sided programming models, including [[SHMEM]], [[UPC]] and [[CAF]], using the [[DMAPP]] API.  [[MPI]] performance improved substantially in the area of messaging-rate despite the lack of hardware-assisted mapping.

Gemini connects directly to the CPUs via HyperTransport, which limits the CPU sockets to those produced by AMD.

### Papers

* [[Media:Gemini-whitepaper.pdf | The Gemini Network]]
* [The Gemini System Interconnect](http://dx.doi.org/10.1109/HOTI.2010.23)
* [Investigating the Impact of the Cielo Cray XE6 Architecture on Scientific Application Codes](http://dx.doi.org/10.1109/IPDPS.2011.342)
* [A preliminary evaluation of the hardware acceleration of the cray gemini interconnect for PGAS languages and comparison with MPI](http://doi.acm.org/10.1145/2088457.2088467)
* [A uGNI-based Asynchronous Message-driven Runtime System for Cray Supercomputers with Gemini Interconnect](http://dx.doi.org/10.1109/IPDPS.2012.127)
* [DMAPP - An API for One-sided Program Models on Baker Systems](https://cug.org/5-publications/proceedings_attendee_lists/CUG10CD/pages/1-program/final_program/CUG10_Proceedings/pages/authors/01-5Monday/03B-tenBruggencate-Paper-2.pdf)

### Random Notes

Modules I need to load:
* module load moab torque rca pmi cce PrgEnv-pgi ugni xtpe-mc12 xtpe-network-gemini

Topology information (from Abhinav Bhatele):
* xtnodestat
* xtprocadmin
* mysql -h sdb -B --disable-column-names -D XTAdmin -e 'select processor_id,x_coord,y_coord,z_coord from processor where processor_type#'\''compute'\'' and processor_status#'\''up'\'''

Places to look for useful system headers:
* /opt/cray/pmi/default/include
* /opt/cray/rca/default/include
* /opt/cray-hss-devel/default/include/rsms/

How to build Global Arrays ('''OLD'''):
```
make TARGET#LINUX64 ARMCI_NETWORK#LIBONESIDED USE_MPI#y LIBMPI#"" LARGE_FILES#y HAS_BLAS#y LIBNUMATOOLKIT_DIR#`pwd`/cray/libnumatoolkit LIBONESIDED_DIR#`pwd`/cray/libonesided FC#ftn _FC#pgf90 COPT#'-O0 -g'
```

## XK

The Cray XK series is similar to the Cray XE except for the presence of GPUs.  It is the first CPU-GPU architecture from Cray.

### Papers

* [http://www.sciencedirect.com/science/article/pii/S187705091200141X An Evaluation of Molecular Dynamics Performance on the Hybrid Cray XK6 Supercomputer]

## XC

The Cray XC series is the implementation of the DARPA-funded [http://www.cray.com/Programs/Cascade.aspx Cascade] architecture, which includes the Cray Aries interconnect.  Unlike the Seastar and Gemini networks, which had a 3D torus topology, the Aries network is a Dragonly topology.  Additionally, Aries talks to the CPU via PCI, which permits both AMD and Intel CPUs, although all known installations are Intel-based.

NERSC [http://www.nersc.gov/users/computational-systems/edison/ Edison] and CSCS [http://www.cscs.ch/fileadmin/user_upload/customers/CSCS_Application_Data/Events/USER_DAY/UD_20-21_Sep_2012/UserDay2012Stringfellow.pdf Piz Daint] are two of the first XC machines.

### Papers and Slides

* [Cray Cascade: a Scalable HPC System based on a Dragonfly Network](http://conferences.computer.org/sc/2012/papers/1000a079.pdf)
* [Cray High Speed Networking](http://www.hoti.org/hoti20/slides/Bob_Alverson.pdf)
* [Cray XC Series Network](https://www.nersc.gov/assets/Uploads/CrayXC30Networking.pdf)
* [NERSC Edison information](http://www.nersc.gov/users/NUG/annual-meetings/2013/nug-2013-training-edison/)

### Topology

#### Background

Thanks to Mike Stewart of NERSC and Dave Strenski of Cray for helping me figure this out.

The following is verbatim from Stewart:
```
To know the physical node location you need to use 'xtprocadmin' or see
/etc/hosts where Cray uses a notation like c12-5c2s7n1, which means the
column 12, row 5, cage 2, slot 7 (blade), node 1.
```

The following is verbatim from Strenski.
```
If you just looking for proximity, then the cname will tell you.
For example.

    c12-5c2s7n0    c12-5c2s7n1    c12-5c2s7n2    c12-5c2s7n3

are all on the same blade connected to the same Aries chip. This
is the closest/fastest connection between nodes.

The next "layer" would be at the chassis level

     c12-5c2s0n[0,1,2,3]              c12-5c2s1n[0,1,2,3]
     c12-5c2s2n[0,1,2,3]              c12-5c2s3n[0,1,2,3]
     c12-5c2s4n[0,1,2,3]              c12-5c2s5n[0,1,2,3]
     c12-5c2s6n[0,1,2,3]              c12-5c2s7n[0,1,2,3]
     c12-5c2s8n[0,1,2,3]              c12-5c2s9n[0,1,2,3]
     c12-5c2s10n[0,1,2,3]             c12-5c2s11n[0,1,2,3]
     c12-5c2s12n[0,1,2,3]             c12-5c2s13n[0,1,2,3]
     c12-5c2s14n[0,1,2,3]             c12-5c2s15n[0,1,2,3]

All of these nodes talk to an aries chip, through a backplane, to
a second aries chip and to the node. This is an all-to-all network.

The next layer is called a group consisting of 6 chassis in two
cabinets.

    c12-5c0s[0,1,2,3,4,5]n[0,1,2,3]
    c12-5c1s[0,1,2,3,4,5]n[0,1,2,3]
    c12-5c2s[0,1,2,3,4,5]n[0,1,2,3]
    c12-5c3s[0,1,2,3,4,5]n[0,1,2,3]
    c12-5c4s[0,1,2,3,4,5]n[0,1,2,3]
    c12-5c5s[0,1,2,3,4,5]n[0,1,2,3]

This is also an all-to-all connection connecting aries in groups of 6.
```

For my own reference, this is what Edison looks like right now (Phase 1):
```
jhammond@edison04:/opt/cray> xtprocadmin
NID (HEX) NODENAME TYPE STATUS MODE
1 0x1 c0-0c0s0n1 service up batch
2 0x2 c0-0c0s0n2 service up batch
5 0x5 c0-0c0s1n1 service up batch
6 0x6 c0-0c0s1n2 service up batch
8 0x8 c0-0c0s2n0 service up other
9 0x9 c0-0c0s2n1 service up other
10 0xa c0-0c0s2n2 service up other
11 0xb c0-0c0s2n3 service up other
12 0xc c0-0c0s3n0 compute up batch
13 0xd c0-0c0s3n1 compute up batch
14 0xe c0-0c0s3n2 compute up batch
15 0xf c0-0c0s3n3 compute up batch
16 0x10 c0-0c0s4n0 compute up batch
17 0x11 c0-0c0s4n1 compute up batch
18 0x12 c0-0c0s4n2 compute up batch
19 0x13 c0-0c0s4n3 compute up batch
20 0x14 c0-0c0s5n0 compute up batch
21 0x15 c0-0c0s5n1 compute up batch
22 0x16 c0-0c0s5n2 compute up batch
23 0x17 c0-0c0s5n3 compute up batch
24 0x18 c0-0c0s6n0 compute up batch
25 0x19 c0-0c0s6n1 compute up batch
26 0x1a c0-0c0s6n2 compute up batch
27 0x1b c0-0c0s6n3 compute up batch
28 0x1c c0-0c0s7n0 compute up batch
29 0x1d c0-0c0s7n1 compute up batch
30 0x1e c0-0c0s7n2 compute up batch
31 0x1f c0-0c0s7n3 compute up batch
32 0x20 c0-0c0s8n0 compute up batch
33 0x21 c0-0c0s8n1 compute up batch
34 0x22 c0-0c0s8n2 compute up batch
35 0x23 c0-0c0s8n3 compute up batch
36 0x24 c0-0c0s9n0 compute up batch
37 0x25 c0-0c0s9n1 compute up batch
38 0x26 c0-0c0s9n2 compute up batch
39 0x27 c0-0c0s9n3 compute up batch
40 0x28 c0-0c0s10n0 compute up batch
41 0x29 c0-0c0s10n1 compute up batch
42 0x2a c0-0c0s10n2 compute up batch
43 0x2b c0-0c0s10n3 compute up batch
44 0x2c c0-0c0s11n0 compute up batch
45 0x2d c0-0c0s11n1 compute up batch
46 0x2e c0-0c0s11n2 compute down batch
47 0x2f c0-0c0s11n3 compute up batch
48 0x30 c0-0c0s12n0 compute up batch
49 0x31 c0-0c0s12n1 compute up batch
50 0x32 c0-0c0s12n2 compute up batch
51 0x33 c0-0c0s12n3 compute up batch
52 0x34 c0-0c0s13n0 compute up batch
53 0x35 c0-0c0s13n1 compute up batch
54 0x36 c0-0c0s13n2 compute up batch
55 0x37 c0-0c0s13n3 compute up batch
56 0x38 c0-0c0s14n0 compute up batch
57 0x39 c0-0c0s14n1 compute up batch
58 0x3a c0-0c0s14n2 compute up batch
59 0x3b c0-0c0s14n3 compute up batch
60 0x3c c0-0c0s15n0 compute up batch
61 0x3d c0-0c0s15n1 compute up batch
62 0x3e c0-0c0s15n2 compute up batch
63 0x3f c0-0c0s15n3 compute up batch
65 0x41 c0-0c1s0n1 service up batch
66 0x42 c0-0c1s0n2 service up batch
69 0x45 c0-0c1s1n1 service up batch
70 0x46 c0-0c1s1n2 service up batch
72 0x48 c0-0c1s2n0 service up other
73 0x49 c0-0c1s2n1 service up other
74 0x4a c0-0c1s2n2 service up other
75 0x4b c0-0c1s2n3 service up other
76 0x4c c0-0c1s3n0 compute up batch
77 0x4d c0-0c1s3n1 compute up batch
78 0x4e c0-0c1s3n2 compute up batch
79 0x4f c0-0c1s3n3 compute up batch
80 0x50 c0-0c1s4n0 compute up batch
81 0x51 c0-0c1s4n1 compute up batch
82 0x52 c0-0c1s4n2 compute up batch
83 0x53 c0-0c1s4n3 compute up batch
84 0x54 c0-0c1s5n0 compute up batch
85 0x55 c0-0c1s5n1 compute up batch
86 0x56 c0-0c1s5n2 compute up batch
87 0x57 c0-0c1s5n3 compute up batch
88 0x58 c0-0c1s6n0 compute up batch
89 0x59 c0-0c1s6n1 compute up batch
90 0x5a c0-0c1s6n2 compute up batch
91 0x5b c0-0c1s6n3 compute up batch
92 0x5c c0-0c1s7n0 compute up batch
93 0x5d c0-0c1s7n1 compute up batch
94 0x5e c0-0c1s7n2 compute up batch
95 0x5f c0-0c1s7n3 compute up batch
96 0x60 c0-0c1s8n0 compute up batch
97 0x61 c0-0c1s8n1 compute up batch
98 0x62 c0-0c1s8n2 compute up batch
99 0x63 c0-0c1s8n3 compute up batch
100 0x64 c0-0c1s9n0 compute up batch
101 0x65 c0-0c1s9n1 compute up batch
102 0x66 c0-0c1s9n2 compute up batch
103 0x67 c0-0c1s9n3 compute up batch
104 0x68 c0-0c1s10n0 compute up batch
105 0x69 c0-0c1s10n1 compute up batch
106 0x6a c0-0c1s10n2 compute up batch
107 0x6b c0-0c1s10n3 compute up batch
108 0x6c c0-0c1s11n0 compute up batch
109 0x6d c0-0c1s11n1 compute up batch
110 0x6e c0-0c1s11n2 compute up batch
111 0x6f c0-0c1s11n3 compute up batch
112 0x70 c0-0c1s12n0 compute up batch
113 0x71 c0-0c1s12n1 compute up batch
114 0x72 c0-0c1s12n2 compute down batch
115 0x73 c0-0c1s12n3 compute up batch
116 0x74 c0-0c1s13n0 compute up batch
117 0x75 c0-0c1s13n1 compute up batch
118 0x76 c0-0c1s13n2 compute up batch
119 0x77 c0-0c1s13n3 compute up batch
120 0x78 c0-0c1s14n0 compute up batch
121 0x79 c0-0c1s14n1 compute up batch
122 0x7a c0-0c1s14n2 compute up batch
123 0x7b c0-0c1s14n3 compute up batch
124 0x7c c0-0c1s15n0 compute up batch
125 0x7d c0-0c1s15n1 compute up batch
126 0x7e c0-0c1s15n2 compute up batch
127 0x7f c0-0c1s15n3 compute up batch
129 0x81 c0-0c2s0n1 service up batch
130 0x82 c0-0c2s0n2 service up batch
133 0x85 c0-0c2s1n1 service up batch
134 0x86 c0-0c2s1n2 service up batch
136 0x88 c0-0c2s2n0 compute up batch
137 0x89 c0-0c2s2n1 compute up batch
138 0x8a c0-0c2s2n2 compute up batch
139 0x8b c0-0c2s2n3 compute up batch
140 0x8c c0-0c2s3n0 compute up batch
141 0x8d c0-0c2s3n1 compute up batch
142 0x8e c0-0c2s3n2 compute up batch
143 0x8f c0-0c2s3n3 compute up batch
144 0x90 c0-0c2s4n0 compute up batch
145 0x91 c0-0c2s4n1 compute up batch
146 0x92 c0-0c2s4n2 compute up batch
147 0x93 c0-0c2s4n3 compute up batch
148 0x94 c0-0c2s5n0 compute up batch
149 0x95 c0-0c2s5n1 compute up batch
150 0x96 c0-0c2s5n2 compute up batch
151 0x97 c0-0c2s5n3 compute up batch
152 0x98 c0-0c2s6n0 compute up batch
153 0x99 c0-0c2s6n1 compute up batch
154 0x9a c0-0c2s6n2 compute up batch
155 0x9b c0-0c2s6n3 compute up batch
156 0x9c c0-0c2s7n0 compute up batch
157 0x9d c0-0c2s7n1 compute up batch
158 0x9e c0-0c2s7n2 compute up batch
159 0x9f c0-0c2s7n3 compute up batch
160 0xa0 c0-0c2s8n0 compute up batch
161 0xa1 c0-0c2s8n1 compute up batch
162 0xa2 c0-0c2s8n2 compute up batch
163 0xa3 c0-0c2s8n3 compute up batch
164 0xa4 c0-0c2s9n0 compute up batch
165 0xa5 c0-0c2s9n1 compute up batch
166 0xa6 c0-0c2s9n2 compute up batch
167 0xa7 c0-0c2s9n3 compute up batch
168 0xa8 c0-0c2s10n0 compute up batch
169 0xa9 c0-0c2s10n1 compute up batch
170 0xaa c0-0c2s10n2 compute up batch
171 0xab c0-0c2s10n3 compute up batch
172 0xac c0-0c2s11n0 compute up batch
173 0xad c0-0c2s11n1 compute up batch
174 0xae c0-0c2s11n2 compute up batch
175 0xaf c0-0c2s11n3 compute up batch
176 0xb0 c0-0c2s12n0 compute up batch
177 0xb1 c0-0c2s12n1 compute up batch
178 0xb2 c0-0c2s12n2 compute up batch
179 0xb3 c0-0c2s12n3 compute up batch
180 0xb4 c0-0c2s13n0 compute up batch
181 0xb5 c0-0c2s13n1 compute up batch
182 0xb6 c0-0c2s13n2 compute up batch
183 0xb7 c0-0c2s13n3 compute up batch
184 0xb8 c0-0c2s14n0 compute up batch
185 0xb9 c0-0c2s14n1 compute up batch
186 0xba c0-0c2s14n2 compute up batch
187 0xbb c0-0c2s14n3 compute up batch
188 0xbc c0-0c2s15n0 compute up batch
189 0xbd c0-0c2s15n1 compute up batch
190 0xbe c0-0c2s15n2 compute up batch
191 0xbf c0-0c2s15n3 compute up batch
193 0xc1 c1-0c0s0n1 service up batch
194 0xc2 c1-0c0s0n2 service up batch
197 0xc5 c1-0c0s1n1 service up batch
198 0xc6 c1-0c0s1n2 service up batch
200 0xc8 c1-0c0s2n0 compute up batch
201 0xc9 c1-0c0s2n1 compute up batch
202 0xca c1-0c0s2n2 compute up batch
203 0xcb c1-0c0s2n3 compute up batch
204 0xcc c1-0c0s3n0 compute up batch
205 0xcd c1-0c0s3n1 compute up batch
206 0xce c1-0c0s3n2 compute up batch
207 0xcf c1-0c0s3n3 compute up batch
208 0xd0 c1-0c0s4n0 compute up batch
209 0xd1 c1-0c0s4n1 compute up batch
210 0xd2 c1-0c0s4n2 compute up batch
211 0xd3 c1-0c0s4n3 compute up batch
212 0xd4 c1-0c0s5n0 compute up batch
213 0xd5 c1-0c0s5n1 compute up batch
214 0xd6 c1-0c0s5n2 compute up batch
215 0xd7 c1-0c0s5n3 compute up batch
216 0xd8 c1-0c0s6n0 compute up batch
217 0xd9 c1-0c0s6n1 compute up batch
218 0xda c1-0c0s6n2 compute up batch
219 0xdb c1-0c0s6n3 compute up batch
220 0xdc c1-0c0s7n0 compute up batch
221 0xdd c1-0c0s7n1 compute up batch
222 0xde c1-0c0s7n2 compute up batch
223 0xdf c1-0c0s7n3 compute up batch
224 0xe0 c1-0c0s8n0 compute up batch
225 0xe1 c1-0c0s8n1 compute up batch
226 0xe2 c1-0c0s8n2 compute up batch
227 0xe3 c1-0c0s8n3 compute up batch
228 0xe4 c1-0c0s9n0 compute up batch
229 0xe5 c1-0c0s9n1 compute up batch
230 0xe6 c1-0c0s9n2 compute up batch
231 0xe7 c1-0c0s9n3 compute up batch
232 0xe8 c1-0c0s10n0 compute up batch
233 0xe9 c1-0c0s10n1 compute up batch
234 0xea c1-0c0s10n2 compute up batch
235 0xeb c1-0c0s10n3 compute up batch
236 0xec c1-0c0s11n0 compute up batch
237 0xed c1-0c0s11n1 compute up batch
238 0xee c1-0c0s11n2 compute up batch
239 0xef c1-0c0s11n3 compute up batch
240 0xf0 c1-0c0s12n0 compute up batch
241 0xf1 c1-0c0s12n1 compute up batch
242 0xf2 c1-0c0s12n2 compute up batch
243 0xf3 c1-0c0s12n3 compute up batch
244 0xf4 c1-0c0s13n0 compute up batch
245 0xf5 c1-0c0s13n1 compute up batch
246 0xf6 c1-0c0s13n2 compute up batch
247 0xf7 c1-0c0s13n3 compute up batch
248 0xf8 c1-0c0s14n0 compute up batch
249 0xf9 c1-0c0s14n1 compute up batch
250 0xfa c1-0c0s14n2 compute up batch
251 0xfb c1-0c0s14n3 compute up batch
252 0xfc c1-0c0s15n0 compute up batch
253 0xfd c1-0c0s15n1 compute up batch
254 0xfe c1-0c0s15n2 compute up batch
255 0xff c1-0c0s15n3 compute up batch
257 0x101 c1-0c1s0n1 service up batch
258 0x102 c1-0c1s0n2 service up batch
261 0x105 c1-0c1s1n1 service up batch
262 0x106 c1-0c1s1n2 service up batch
264 0x108 c1-0c1s2n0 service up batch
265 0x109 c1-0c1s2n1 service up batch
266 0x10a c1-0c1s2n2 compute up batch
267 0x10b c1-0c1s2n3 compute up batch
268 0x10c c1-0c1s3n0 compute up batch
269 0x10d c1-0c1s3n1 compute up batch
270 0x10e c1-0c1s3n2 compute up batch
271 0x10f c1-0c1s3n3 compute up batch
272 0x110 c1-0c1s4n0 compute up batch
273 0x111 c1-0c1s4n1 compute up batch
274 0x112 c1-0c1s4n2 compute up batch
275 0x113 c1-0c1s4n3 compute up batch
276 0x114 c1-0c1s5n0 compute up batch
277 0x115 c1-0c1s5n1 compute up batch
278 0x116 c1-0c1s5n2 compute up batch
279 0x117 c1-0c1s5n3 compute up batch
280 0x118 c1-0c1s6n0 compute up batch
281 0x119 c1-0c1s6n1 compute up batch
282 0x11a c1-0c1s6n2 compute up batch
283 0x11b c1-0c1s6n3 compute up batch
284 0x11c c1-0c1s7n0 compute up batch
285 0x11d c1-0c1s7n1 compute up batch
286 0x11e c1-0c1s7n2 compute up batch
287 0x11f c1-0c1s7n3 compute up batch
288 0x120 c1-0c1s8n0 compute up batch
289 0x121 c1-0c1s8n1 compute up batch
290 0x122 c1-0c1s8n2 compute up batch
291 0x123 c1-0c1s8n3 compute up batch
292 0x124 c1-0c1s9n0 compute up batch
293 0x125 c1-0c1s9n1 compute up batch
294 0x126 c1-0c1s9n2 compute up batch
295 0x127 c1-0c1s9n3 compute up batch
296 0x128 c1-0c1s10n0 compute up batch
297 0x129 c1-0c1s10n1 compute up batch
298 0x12a c1-0c1s10n2 compute up batch
299 0x12b c1-0c1s10n3 compute up batch
300 0x12c c1-0c1s11n0 compute up batch
301 0x12d c1-0c1s11n1 compute up batch
302 0x12e c1-0c1s11n2 compute up batch
303 0x12f c1-0c1s11n3 compute up batch
304 0x130 c1-0c1s12n0 compute up batch
305 0x131 c1-0c1s12n1 compute up batch
306 0x132 c1-0c1s12n2 compute up batch
307 0x133 c1-0c1s12n3 compute up batch
308 0x134 c1-0c1s13n0 compute up batch
309 0x135 c1-0c1s13n1 compute up batch
310 0x136 c1-0c1s13n2 compute up batch
311 0x137 c1-0c1s13n3 compute up batch
312 0x138 c1-0c1s14n0 compute up batch
313 0x139 c1-0c1s14n1 compute up batch
314 0x13a c1-0c1s14n2 compute up batch
315 0x13b c1-0c1s14n3 compute up batch
316 0x13c c1-0c1s15n0 compute up batch
317 0x13d c1-0c1s15n1 compute up batch
318 0x13e c1-0c1s15n2 compute up batch
319 0x13f c1-0c1s15n3 compute up batch
320 0x140 c1-0c2s0n0 service up batch
321 0x141 c1-0c2s0n1 service up batch
322 0x142 c1-0c2s0n2 compute up batch
323 0x143 c1-0c2s0n3 compute up batch
325 0x145 c1-0c2s1n1 service up batch
326 0x146 c1-0c2s1n2 service up batch
328 0x148 c1-0c2s2n0 compute up batch
329 0x149 c1-0c2s2n1 compute up batch
330 0x14a c1-0c2s2n2 compute up batch
331 0x14b c1-0c2s2n3 compute up batch
332 0x14c c1-0c2s3n0 compute up batch
333 0x14d c1-0c2s3n1 compute up batch
334 0x14e c1-0c2s3n2 compute up batch
335 0x14f c1-0c2s3n3 compute up batch
336 0x150 c1-0c2s4n0 compute up batch
337 0x151 c1-0c2s4n1 compute up batch
338 0x152 c1-0c2s4n2 compute up batch
339 0x153 c1-0c2s4n3 compute up batch
340 0x154 c1-0c2s5n0 compute up batch
341 0x155 c1-0c2s5n1 compute up batch
342 0x156 c1-0c2s5n2 compute up batch
343 0x157 c1-0c2s5n3 compute up batch
344 0x158 c1-0c2s6n0 compute up batch
345 0x159 c1-0c2s6n1 compute up batch
346 0x15a c1-0c2s6n2 compute up batch
347 0x15b c1-0c2s6n3 compute up batch
348 0x15c c1-0c2s7n0 compute up batch
349 0x15d c1-0c2s7n1 compute up batch
350 0x15e c1-0c2s7n2 compute up batch
351 0x15f c1-0c2s7n3 compute up batch
352 0x160 c1-0c2s8n0 compute up batch
353 0x161 c1-0c2s8n1 compute up batch
354 0x162 c1-0c2s8n2 compute up batch
355 0x163 c1-0c2s8n3 compute up batch
356 0x164 c1-0c2s9n0 compute up batch
357 0x165 c1-0c2s9n1 compute up batch
358 0x166 c1-0c2s9n2 compute up batch
359 0x167 c1-0c2s9n3 compute up batch
360 0x168 c1-0c2s10n0 compute up batch
361 0x169 c1-0c2s10n1 compute up batch
362 0x16a c1-0c2s10n2 compute up batch
363 0x16b c1-0c2s10n3 compute up batch
364 0x16c c1-0c2s11n0 compute up batch
365 0x16d c1-0c2s11n1 compute up batch
366 0x16e c1-0c2s11n2 compute up batch
367 0x16f c1-0c2s11n3 compute up batch
368 0x170 c1-0c2s12n0 compute up batch
369 0x171 c1-0c2s12n1 compute up batch
370 0x172 c1-0c2s12n2 compute up batch
371 0x173 c1-0c2s12n3 compute up batch
372 0x174 c1-0c2s13n0 compute up batch
373 0x175 c1-0c2s13n1 compute up batch
374 0x176 c1-0c2s13n2 compute up batch
375 0x177 c1-0c2s13n3 compute up batch
376 0x178 c1-0c2s14n0 compute up batch
377 0x179 c1-0c2s14n1 compute up batch
378 0x17a c1-0c2s14n2 compute up batch
379 0x17b c1-0c2s14n3 compute up batch
380 0x17c c1-0c2s15n0 compute up batch
381 0x17d c1-0c2s15n1 compute up batch
382 0x17e c1-0c2s15n2 compute up batch
383 0x17f c1-0c2s15n3 compute up batch
385 0x181 c2-0c0s0n1 service up batch
386 0x182 c2-0c0s0n2 service up batch
389 0x185 c2-0c0s1n1 service up batch
390 0x186 c2-0c0s1n2 service up batch
392 0x188 c2-0c0s2n0 compute up batch
393 0x189 c2-0c0s2n1 compute up batch
394 0x18a c2-0c0s2n2 compute up batch
395 0x18b c2-0c0s2n3 compute up batch
396 0x18c c2-0c0s3n0 compute up batch
397 0x18d c2-0c0s3n1 compute up batch
398 0x18e c2-0c0s3n2 compute up batch
399 0x18f c2-0c0s3n3 compute up batch
400 0x190 c2-0c0s4n0 compute up batch
401 0x191 c2-0c0s4n1 compute up batch
402 0x192 c2-0c0s4n2 compute up batch
403 0x193 c2-0c0s4n3 compute up batch
404 0x194 c2-0c0s5n0 compute up batch
405 0x195 c2-0c0s5n1 compute up batch
406 0x196 c2-0c0s5n2 compute up batch
407 0x197 c2-0c0s5n3 compute up batch
408 0x198 c2-0c0s6n0 compute up batch
409 0x199 c2-0c0s6n1 compute up batch
410 0x19a c2-0c0s6n2 compute up batch
411 0x19b c2-0c0s6n3 compute up batch
412 0x19c c2-0c0s7n0 compute up batch
413 0x19d c2-0c0s7n1 compute up batch
414 0x19e c2-0c0s7n2 compute up batch
415 0x19f c2-0c0s7n3 compute up batch
416 0x1a0 c2-0c0s8n0 compute up batch
417 0x1a1 c2-0c0s8n1 compute up batch
418 0x1a2 c2-0c0s8n2 compute up batch
419 0x1a3 c2-0c0s8n3 compute up batch
420 0x1a4 c2-0c0s9n0 compute up batch
421 0x1a5 c2-0c0s9n1 compute up batch
422 0x1a6 c2-0c0s9n2 compute up batch
423 0x1a7 c2-0c0s9n3 compute up batch
424 0x1a8 c2-0c0s10n0 compute up batch
425 0x1a9 c2-0c0s10n1 compute up batch
426 0x1aa c2-0c0s10n2 compute up batch
427 0x1ab c2-0c0s10n3 compute up batch
428 0x1ac c2-0c0s11n0 compute up batch
429 0x1ad c2-0c0s11n1 compute up batch
430 0x1ae c2-0c0s11n2 compute up batch
431 0x1af c2-0c0s11n3 compute up batch
432 0x1b0 c2-0c0s12n0 compute up batch
433 0x1b1 c2-0c0s12n1 compute up batch
434 0x1b2 c2-0c0s12n2 compute up batch
435 0x1b3 c2-0c0s12n3 compute up batch
436 0x1b4 c2-0c0s13n0 compute up batch
437 0x1b5 c2-0c0s13n1 compute up batch
438 0x1b6 c2-0c0s13n2 compute up batch
439 0x1b7 c2-0c0s13n3 compute up batch
440 0x1b8 c2-0c0s14n0 compute up batch
441 0x1b9 c2-0c0s14n1 compute up batch
442 0x1ba c2-0c0s14n2 compute up batch
443 0x1bb c2-0c0s14n3 compute up batch
444 0x1bc c2-0c0s15n0 compute up batch
445 0x1bd c2-0c0s15n1 compute up batch
446 0x1be c2-0c0s15n2 compute up batch
447 0x1bf c2-0c0s15n3 compute up batch
449 0x1c1 c2-0c1s0n1 service up batch
450 0x1c2 c2-0c1s0n2 service up batch
453 0x1c5 c2-0c1s1n1 service up batch
454 0x1c6 c2-0c1s1n2 service up batch
456 0x1c8 c2-0c1s2n0 compute up batch
457 0x1c9 c2-0c1s2n1 compute up batch
458 0x1ca c2-0c1s2n2 compute up batch
459 0x1cb c2-0c1s2n3 compute up batch
460 0x1cc c2-0c1s3n0 compute up batch
461 0x1cd c2-0c1s3n1 compute up batch
462 0x1ce c2-0c1s3n2 compute up batch
463 0x1cf c2-0c1s3n3 compute up batch
464 0x1d0 c2-0c1s4n0 compute up batch
465 0x1d1 c2-0c1s4n1 compute up batch
466 0x1d2 c2-0c1s4n2 compute up batch
467 0x1d3 c2-0c1s4n3 compute up batch
468 0x1d4 c2-0c1s5n0 compute up batch
469 0x1d5 c2-0c1s5n1 compute up batch
470 0x1d6 c2-0c1s5n2 compute up batch
471 0x1d7 c2-0c1s5n3 compute up batch
472 0x1d8 c2-0c1s6n0 compute up batch
473 0x1d9 c2-0c1s6n1 compute up batch
474 0x1da c2-0c1s6n2 compute up batch
475 0x1db c2-0c1s6n3 compute up batch
476 0x1dc c2-0c1s7n0 compute up batch
477 0x1dd c2-0c1s7n1 compute up batch
478 0x1de c2-0c1s7n2 compute up batch
479 0x1df c2-0c1s7n3 compute up batch
480 0x1e0 c2-0c1s8n0 compute up batch
481 0x1e1 c2-0c1s8n1 compute up batch
482 0x1e2 c2-0c1s8n2 compute up batch
483 0x1e3 c2-0c1s8n3 compute up batch
484 0x1e4 c2-0c1s9n0 compute up batch
485 0x1e5 c2-0c1s9n1 compute up batch
486 0x1e6 c2-0c1s9n2 compute up batch
487 0x1e7 c2-0c1s9n3 compute up batch
488 0x1e8 c2-0c1s10n0 compute up batch
489 0x1e9 c2-0c1s10n1 compute up batch
490 0x1ea c2-0c1s10n2 compute up batch
491 0x1eb c2-0c1s10n3 compute up batch
492 0x1ec c2-0c1s11n0 compute up batch
493 0x1ed c2-0c1s11n1 compute up batch
494 0x1ee c2-0c1s11n2 compute up batch
495 0x1ef c2-0c1s11n3 compute up batch
496 0x1f0 c2-0c1s12n0 compute up batch
497 0x1f1 c2-0c1s12n1 compute up batch
498 0x1f2 c2-0c1s12n2 compute up batch
499 0x1f3 c2-0c1s12n3 compute up batch
500 0x1f4 c2-0c1s13n0 compute up batch
501 0x1f5 c2-0c1s13n1 compute up batch
502 0x1f6 c2-0c1s13n2 compute up batch
503 0x1f7 c2-0c1s13n3 compute up batch
504 0x1f8 c2-0c1s14n0 compute up batch
505 0x1f9 c2-0c1s14n1 compute up batch
506 0x1fa c2-0c1s14n2 compute up batch
507 0x1fb c2-0c1s14n3 compute up batch
508 0x1fc c2-0c1s15n0 compute up batch
509 0x1fd c2-0c1s15n1 compute up batch
510 0x1fe c2-0c1s15n2 compute up batch
511 0x1ff c2-0c1s15n3 compute up batch
513 0x201 c2-0c2s0n1 service up batch
514 0x202 c2-0c2s0n2 service up batch
517 0x205 c2-0c2s1n1 service up batch
518 0x206 c2-0c2s1n2 service up batch
520 0x208 c2-0c2s2n0 compute up batch
521 0x209 c2-0c2s2n1 compute up batch
522 0x20a c2-0c2s2n2 compute up batch
523 0x20b c2-0c2s2n3 compute up batch
524 0x20c c2-0c2s3n0 compute up batch
525 0x20d c2-0c2s3n1 compute up batch
526 0x20e c2-0c2s3n2 compute up batch
527 0x20f c2-0c2s3n3 compute up batch
528 0x210 c2-0c2s4n0 compute up batch
529 0x211 c2-0c2s4n1 compute up batch
530 0x212 c2-0c2s4n2 compute up batch
531 0x213 c2-0c2s4n3 compute up batch
532 0x214 c2-0c2s5n0 compute up batch
533 0x215 c2-0c2s5n1 compute up batch
534 0x216 c2-0c2s5n2 compute up batch
535 0x217 c2-0c2s5n3 compute up batch
536 0x218 c2-0c2s6n0 compute up batch
537 0x219 c2-0c2s6n1 compute up batch
538 0x21a c2-0c2s6n2 compute up batch
539 0x21b c2-0c2s6n3 compute up batch
540 0x21c c2-0c2s7n0 compute up batch
541 0x21d c2-0c2s7n1 compute up batch
542 0x21e c2-0c2s7n2 compute up batch
543 0x21f c2-0c2s7n3 compute up batch
544 0x220 c2-0c2s8n0 compute up batch
545 0x221 c2-0c2s8n1 compute up batch
546 0x222 c2-0c2s8n2 compute up batch
547 0x223 c2-0c2s8n3 compute up batch
548 0x224 c2-0c2s9n0 compute up batch
549 0x225 c2-0c2s9n1 compute up batch
550 0x226 c2-0c2s9n2 compute up batch
551 0x227 c2-0c2s9n3 compute up batch
552 0x228 c2-0c2s10n0 compute up batch
553 0x229 c2-0c2s10n1 compute up batch
554 0x22a c2-0c2s10n2 compute up batch
555 0x22b c2-0c2s10n3 compute up batch
556 0x22c c2-0c2s11n0 compute up batch
557 0x22d c2-0c2s11n1 compute up batch
558 0x22e c2-0c2s11n2 compute up batch
559 0x22f c2-0c2s11n3 compute up batch
560 0x230 c2-0c2s12n0 compute up batch
561 0x231 c2-0c2s12n1 compute up batch
562 0x232 c2-0c2s12n2 compute up batch
563 0x233 c2-0c2s12n3 compute up batch
564 0x234 c2-0c2s13n0 compute up batch
565 0x235 c2-0c2s13n1 compute up batch
566 0x236 c2-0c2s13n2 compute up batch
567 0x237 c2-0c2s13n3 compute up batch
568 0x238 c2-0c2s14n0 compute up batch
569 0x239 c2-0c2s14n1 compute up batch
570 0x23a c2-0c2s14n2 compute up batch
571 0x23b c2-0c2s14n3 compute up batch
572 0x23c c2-0c2s15n0 compute up batch
573 0x23d c2-0c2s15n1 compute up batch
574 0x23e c2-0c2s15n2 compute up batch
575 0x23f c2-0c2s15n3 compute up batch
577 0x241 c3-0c0s0n1 service up batch
578 0x242 c3-0c0s0n2 service up batch
581 0x245 c3-0c0s1n1 service up batch
582 0x246 c3-0c0s1n2 service up batch
584 0x248 c3-0c0s2n0 compute up batch
585 0x249 c3-0c0s2n1 compute down batch
586 0x24a c3-0c0s2n2 compute up batch
587 0x24b c3-0c0s2n3 compute up batch
588 0x24c c3-0c0s3n0 compute up batch
589 0x24d c3-0c0s3n1 compute up batch
590 0x24e c3-0c0s3n2 compute up batch
591 0x24f c3-0c0s3n3 compute up batch
592 0x250 c3-0c0s4n0 compute up batch
593 0x251 c3-0c0s4n1 compute up batch
594 0x252 c3-0c0s4n2 compute up batch
595 0x253 c3-0c0s4n3 compute up batch
596 0x254 c3-0c0s5n0 compute up batch
597 0x255 c3-0c0s5n1 compute up batch
598 0x256 c3-0c0s5n2 compute up batch
599 0x257 c3-0c0s5n3 compute up batch
600 0x258 c3-0c0s6n0 compute up batch
601 0x259 c3-0c0s6n1 compute up batch
602 0x25a c3-0c0s6n2 compute up batch
603 0x25b c3-0c0s6n3 compute up batch
604 0x25c c3-0c0s7n0 compute up batch
605 0x25d c3-0c0s7n1 compute up batch
606 0x25e c3-0c0s7n2 compute up batch
607 0x25f c3-0c0s7n3 compute up batch
608 0x260 c3-0c0s8n0 compute up batch
609 0x261 c3-0c0s8n1 compute up batch
610 0x262 c3-0c0s8n2 compute up batch
611 0x263 c3-0c0s8n3 compute up batch
612 0x264 c3-0c0s9n0 compute up batch
613 0x265 c3-0c0s9n1 compute up batch
614 0x266 c3-0c0s9n2 compute up batch
615 0x267 c3-0c0s9n3 compute up batch
616 0x268 c3-0c0s10n0 compute up batch
617 0x269 c3-0c0s10n1 compute up batch
618 0x26a c3-0c0s10n2 compute up batch
619 0x26b c3-0c0s10n3 compute up batch
620 0x26c c3-0c0s11n0 compute up batch
621 0x26d c3-0c0s11n1 compute up batch
622 0x26e c3-0c0s11n2 compute up batch
623 0x26f c3-0c0s11n3 compute up batch
624 0x270 c3-0c0s12n0 compute up batch
625 0x271 c3-0c0s12n1 compute up batch
626 0x272 c3-0c0s12n2 compute up batch
627 0x273 c3-0c0s12n3 compute up batch
628 0x274 c3-0c0s13n0 compute up batch
629 0x275 c3-0c0s13n1 compute up batch
630 0x276 c3-0c0s13n2 compute up batch
631 0x277 c3-0c0s13n3 compute up batch
632 0x278 c3-0c0s14n0 compute up batch
633 0x279 c3-0c0s14n1 compute up batch
634 0x27a c3-0c0s14n2 compute up batch
635 0x27b c3-0c0s14n3 compute up batch
636 0x27c c3-0c0s15n0 compute up batch
637 0x27d c3-0c0s15n1 compute up batch
638 0x27e c3-0c0s15n2 compute up batch
639 0x27f c3-0c0s15n3 compute up batch
641 0x281 c3-0c1s0n1 service up batch
642 0x282 c3-0c1s0n2 service up batch
645 0x285 c3-0c1s1n1 service up batch
646 0x286 c3-0c1s1n2 service up batch
648 0x288 c3-0c1s2n0 service up batch
649 0x289 c3-0c1s2n1 service up batch
650 0x28a c3-0c1s2n2 compute up batch
651 0x28b c3-0c1s2n3 compute up batch
652 0x28c c3-0c1s3n0 compute up batch
653 0x28d c3-0c1s3n1 compute up batch
654 0x28e c3-0c1s3n2 compute up batch
655 0x28f c3-0c1s3n3 compute up batch
656 0x290 c3-0c1s4n0 compute up batch
657 0x291 c3-0c1s4n1 compute up batch
658 0x292 c3-0c1s4n2 compute up batch
659 0x293 c3-0c1s4n3 compute up batch
660 0x294 c3-0c1s5n0 compute up batch
661 0x295 c3-0c1s5n1 compute up batch
662 0x296 c3-0c1s5n2 compute up batch
663 0x297 c3-0c1s5n3 compute up batch
664 0x298 c3-0c1s6n0 compute up batch
665 0x299 c3-0c1s6n1 compute up batch
666 0x29a c3-0c1s6n2 compute up batch
667 0x29b c3-0c1s6n3 compute up batch
668 0x29c c3-0c1s7n0 compute up batch
669 0x29d c3-0c1s7n1 compute up batch
670 0x29e c3-0c1s7n2 compute up batch
671 0x29f c3-0c1s7n3 compute up batch
672 0x2a0 c3-0c1s8n0 compute up batch
673 0x2a1 c3-0c1s8n1 compute up batch
674 0x2a2 c3-0c1s8n2 compute up batch
675 0x2a3 c3-0c1s8n3 compute up batch
676 0x2a4 c3-0c1s9n0 compute up batch
677 0x2a5 c3-0c1s9n1 compute up batch
678 0x2a6 c3-0c1s9n2 compute up batch
679 0x2a7 c3-0c1s9n3 compute up batch
680 0x2a8 c3-0c1s10n0 compute up batch
681 0x2a9 c3-0c1s10n1 compute up batch
682 0x2aa c3-0c1s10n2 compute up batch
683 0x2ab c3-0c1s10n3 compute up batch
684 0x2ac c3-0c1s11n0 compute up batch
685 0x2ad c3-0c1s11n1 compute up batch
686 0x2ae c3-0c1s11n2 compute up batch
687 0x2af c3-0c1s11n3 compute up batch
688 0x2b0 c3-0c1s12n0 compute up batch
689 0x2b1 c3-0c1s12n1 compute up batch
690 0x2b2 c3-0c1s12n2 compute up batch
691 0x2b3 c3-0c1s12n3 compute up batch
692 0x2b4 c3-0c1s13n0 compute up batch
693 0x2b5 c3-0c1s13n1 compute up batch
694 0x2b6 c3-0c1s13n2 compute up batch
695 0x2b7 c3-0c1s13n3 compute up batch
696 0x2b8 c3-0c1s14n0 compute up batch
697 0x2b9 c3-0c1s14n1 compute up batch
698 0x2ba c3-0c1s14n2 compute up batch
699 0x2bb c3-0c1s14n3 compute up batch
700 0x2bc c3-0c1s15n0 compute up batch
701 0x2bd c3-0c1s15n1 compute up batch
702 0x2be c3-0c1s15n2 compute up batch
703 0x2bf c3-0c1s15n3 compute up batch
704 0x2c0 c3-0c2s0n0 service up batch
705 0x2c1 c3-0c2s0n1 service up batch
706 0x2c2 c3-0c2s0n2 compute up batch
707 0x2c3 c3-0c2s0n3 compute up batch
709 0x2c5 c3-0c2s1n1 service up batch
710 0x2c6 c3-0c2s1n2 service up batch
712 0x2c8 c3-0c2s2n0 compute up batch
713 0x2c9 c3-0c2s2n1 compute up batch
714 0x2ca c3-0c2s2n2 compute up batch
715 0x2cb c3-0c2s2n3 compute up batch
716 0x2cc c3-0c2s3n0 compute up batch
717 0x2cd c3-0c2s3n1 compute up batch
718 0x2ce c3-0c2s3n2 compute up batch
719 0x2cf c3-0c2s3n3 compute up batch
720 0x2d0 c3-0c2s4n0 compute up batch
721 0x2d1 c3-0c2s4n1 compute up batch
722 0x2d2 c3-0c2s4n2 compute up batch
723 0x2d3 c3-0c2s4n3 compute up batch
724 0x2d4 c3-0c2s5n0 compute up batch
725 0x2d5 c3-0c2s5n1 compute up batch
726 0x2d6 c3-0c2s5n2 compute up batch
727 0x2d7 c3-0c2s5n3 compute up batch
728 0x2d8 c3-0c2s6n0 compute up batch
729 0x2d9 c3-0c2s6n1 compute up batch
730 0x2da c3-0c2s6n2 compute up batch
731 0x2db c3-0c2s6n3 compute up batch
732 0x2dc c3-0c2s7n0 compute up batch
733 0x2dd c3-0c2s7n1 compute up batch
734 0x2de c3-0c2s7n2 compute up batch
735 0x2df c3-0c2s7n3 compute up batch
736 0x2e0 c3-0c2s8n0 compute up batch
737 0x2e1 c3-0c2s8n1 compute up batch
738 0x2e2 c3-0c2s8n2 compute up batch
739 0x2e3 c3-0c2s8n3 compute up batch
740 0x2e4 c3-0c2s9n0 compute up batch
741 0x2e5 c3-0c2s9n1 compute up batch
742 0x2e6 c3-0c2s9n2 compute up batch
743 0x2e7 c3-0c2s9n3 compute up batch
744 0x2e8 c3-0c2s10n0 compute up batch
745 0x2e9 c3-0c2s10n1 compute up batch
746 0x2ea c3-0c2s10n2 compute up batch
747 0x2eb c3-0c2s10n3 compute up batch
748 0x2ec c3-0c2s11n0 compute up batch
749 0x2ed c3-0c2s11n1 compute up batch
750 0x2ee c3-0c2s11n2 compute up batch
751 0x2ef c3-0c2s11n3 compute up batch
752 0x2f0 c3-0c2s12n0 compute up batch
753 0x2f1 c3-0c2s12n1 compute up batch
754 0x2f2 c3-0c2s12n2 compute up batch
755 0x2f3 c3-0c2s12n3 compute up batch
756 0x2f4 c3-0c2s13n0 compute up batch
757 0x2f5 c3-0c2s13n1 compute up batch
758 0x2f6 c3-0c2s13n2 compute up batch
759 0x2f7 c3-0c2s13n3 compute up batch
760 0x2f8 c3-0c2s14n0 compute up batch
761 0x2f9 c3-0c2s14n1 compute up batch
762 0x2fa c3-0c2s14n2 compute up batch
763 0x2fb c3-0c2s14n3 compute up batch
764 0x2fc c3-0c2s15n0 compute up batch
765 0x2fd c3-0c2s15n1 compute up batch
766 0x2fe c3-0c2s15n2 compute up batch
767 0x2ff c3-0c2s15n3 compute up batch
```

Not from the logins, but inside of a job (including an interactive one), one can get the aforementioned information from the following files:
```
jhammond@nid00265:/global/u1/j/jhammond/OSPRI/trunk/tests/devices/dmapp> ls /proc/cray_xt/
cname  nid
jhammond@nid00265:/global/u1/j/jhammond/OSPRI/trunk/tests/devices/dmapp> ls /proc/cray_xt/cname 
/proc/cray_xt/cname
jhammond@nid00265:/global/u1/j/jhammond/OSPRI/trunk/tests/devices/dmapp> more /proc/cray_xt/cname 
c1-0c1s2n1
jhammond@nid00265:/global/u1/j/jhammond/OSPRI/trunk/tests/devices/dmapp> more /proc/cray_xt/nid 
265
```

#### XC Topology

See ```xctopo.h```, ```xctopo.c``` and ```test.c``` in the repo.

# System Software

Cray provides an excellent implementation of the [[SHMEM]] runtime as well as optimized [[UPC]] and [[CAF]] compilers on all of their systems.

## DMAPP

See [[DMAPP]].  This API is available on the Cray XE, XK and XC architectures, but not the XT architecture.

## Topology

See ```cray.c``` in the repo for older info.

## More Linux on the Compute Nodes

Running ```make check``` interactively sometimes requires shell commands that aren't loaded by default in the stripped-down Cray Linux Environment.  The following option resolves this.

```
export CRAY_ROOTFS#DSL
```
