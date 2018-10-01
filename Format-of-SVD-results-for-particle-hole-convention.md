| Dataset         | Type and dimensions               | Description                                               |
|-----------------|-----------------------------------|-----------------------------------------------------------|
| info/type       | _string_                          | "PH"                                                      |  
| info/Lambda     | _double_                          | Dimensionless parameter                                   |  
| info/boson_freq | _int_                             | Bosonic frequency                                         |
| info/Nl         | _int_                             | Linear dimension of basis                                 | 
| info/Nfreqs     | _int_                             | Number of sampling frequency points                       | 
| info/Nsvalues   | _int_                             | Number of singular values                                 | 
| info/freqs      | _int_(Nfreqs, 2)                  | Sampling frequency points                                 | 
| data/S          | _double_(Nsvalues)                | Singular values                                           | 
| data/U          | _double_(2, Nfreqs, Nsvalues)      | Left singular vectors                                     | 
| data/Vh         | _double_(2, 3, 2, 2, Nl, Nl, Nsvalues)| Right singular vectors  (transposed)                       | 
