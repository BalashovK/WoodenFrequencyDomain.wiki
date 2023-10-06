If you do not like wooden pattern in your cozy frequency domain, add one of these lines to your code:

d = d.astype(np.float32)
before calculating Gaussian

or

gaussian_spatial = gaussian_spatial.astype(np.complex64)
before fft

that will kill the buzz