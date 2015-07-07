Gasoline/ChaNGa and associated analysis tools expect input to be in units where `G = 1`.  See [Code Units](Code-Units) for details.
# Tipsy

This format was first created for the [Tipsy](http://www-hpcc.astro.washington.edu/tools/tipsy/tipsy.html) X11-based visualization system.  It consists of binary write()s of the C structures used in Tipsy.
At the beginning of the file is a header defined by the C structure:
```
struct {
        double time ;
        int nbodies ;
        int ndim ;
        int nsph ;
        int ndark ;
        int nstar ;
        int pad;
    } ;
```
Where `time` is either the time in simulation units, or for cosmological simulations, the expansion factor of this snapshot, `nbodies` is the total number of particles, `ndim` is the dimension (always 3) `nsph` is the number of SPH particles, `ndark` is the number of dark matter particles, and `nstar` is the number of star particles.  `pad` makes the structure 64 bit aligned, and was added to the format after 64 bit machines became common.  Note that `nbodies = nsph + ndark + nstar`.

Following the header is an array of `nsph` gas particle structures defined by:
```
struct gas_particle {
        float mass;
        float pos[3];
        float vel[3];
        float rho;
        float temp;
        float hsmooth;
        float metals ;
        float phi ;
    } ;
```
where `mass`, `pos` and `vel` are obvious, `rho` is the gas density, `temp` is the gas temperature, `hsmooth` is the _gravitational_ softening, `metals` is the metalicity and `phi` is the gravitational potential.