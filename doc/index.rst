.. _camera-lambda:

Lambda / Xspectrum
---------------------------

.. image:: lambda.png

Introduction
````````````

LAMBDA is a next-generation pixel detector for X-rays, based on Medipix3 technology. It is a photon-counting detector, making it effectively noise free, and it offers a high frame rate of up to 23,000 frames per second (with no readout deadtime) and a small pixel size of 55 µm. It is available in a wide variety of sizes and configurations for different applications, and can be equipped with different sensor materials to allow high detection efficiency even at high X-ray energies. The system also has “colour imaging” capabilities, where X-rays hitting the detector can be divided into two energy ranges (**\***). Developed by DESY for use at the PETRA-III synchrotron, the system is designed for high reliability, and has external triggering and gating capability for synchronisation with the rest of the experiment. It can be easily integrated into common beamline control systems.


Installation & Module configuration
```````````````````````````````````

Follow the generic instructions in :ref:`build_installation`. If using CMake directly, add the following flag:

.. code-block:: sh

 -DLIMACAMERA_LAMBDA=true

For the Tango server installation, refers to :ref:`tango_installation`.

The conda packages bring the X-Spectrum SDK (libxsp), no manual build is needed:

.. code-block:: sh

  conda create -n lambda -c conda-forge -c esrf-bcu lima-camera-lambda-tango


Installation on another computer
................................

The detector is sold with a control computer, but it can be moved to a standard Linux computer.

1. Network: one 1G link for control and the 10G data links, with the IP addresses and MTU (9600 for data) of the
   manufacturer computer (``/etc/network/interfaces.d/detector``). NIC settings of the data links:

   .. code-block:: sh

     ethtool -G <interface> rx 4096
     ethtool -C <interface> adaptive-rx off rx-usecs 60

2. UDP buffer: the default ``net.core.rmem_max`` is too small and causes packet losses. Set it to 256 MB in
   ``/etc/sysctl.d/``:

   .. code-block:: sh

     net.core.rmem_max = 268435456

3. Copy ``/opt/xsp/config`` from the manufacturer computer, and update the ``system*.yml`` files:

   * ``receivers/links/mac``: MAC addresses of the new data interfaces.
   * ``decoding/ram-use``: frame buffer of the SDK, must fit in the RAM together with the Lima buffers
     (``BufferMaxMemory``).
   * ``compression/compressor``: ``none``.

To check packet losses, compare before and after an acquisition the UDP ``InErrors`` counter
(``grep Udp: /proc/net/snmp``) and ``rx_alloc_fail`` (``ethtool -S <interface>``). ``UdpRcvbufErrors`` alone does not show
all the losses.

If the computer is too slow to decode the frames, the SDK buffer fills up and frames are lost without any network error.
They are counted by the Tango attribute ``nb_bad_frames``. Increase ``decoding/ram-use`` and ``decoding/threads``, or
reduce the frame rate.


Initialisation and Capabilities
````````````````````````````````


Camera initialisation
......................

The camera will be initialized  by creating the :cpp:class:`Lambda::Camera` object. The constructor
will take care of your detector configuration according to the SDK installation setup done before.
The Camera::Camera() constructor requires the full path of the configuration file installed on the control computer,
e.g. /opt/xsp/config/system.yml. This file also sets the bit depth (``bit-depth``: 12 or 24).

Std capabilites
................

This plugin has been implement in respect of the mandatory capabilites but with some limitations which
are due to the camera and SDK features.  We provide here further information for a better understanding
of the detector specific capabilities.

* HwDetInfo

  getCurrImageType/getDefImageType(): Bpp12 or Bpp24, according to the ``bit-depth`` of the configuration file.

  setCurrImageType(): this method does not change the image type, which is fixed by the configuration file.

* HwSync

  get/setTrigMode(): the supported modes are IntTrig, ExtTrigSingle and ExtTrigMult.

Optional capabilites
........................

None of the hardware capability like HwRoi, HwBin have been implemented.


Configuration
`````````````

No specific hardware configuration is needed with the control computer sold with the detector. For another computer, see
the installation section above.


How to use
````````````
This is a python code example for a simple test:

.. code-block:: python

  from Lima import Lambda
  from Lima import Core

  cam = Lambda.Camera('/opt/xsp/config/system.yml')
  hwint = Lambda.Interface(cam)
  ct = Core.CtControl(hwint)

  acq = ct.acquisition()

  # set the detector energy threshold
  cam.setEnergyThreshold(6.0)

  # setting new file parameters and autosaving mode
  saving=ct.saving()

  # set saving in HDF5 bitshuffle compression
  pars=saving.getParameters()
  pars.directory='/data1/test_lima'
  pars.prefix='test1_'
  pars.suffix='.h5'
  pars.fileFormat=Core.CtSaving.HDF5BS
  pars.savingMode=Core.CtSaving.AutoFrame
  saving.setParameters(pars)

  # now ask for 2 sec. exposure and 10 frames
  acq.setAcqExpoTime(2)
  acq.setAcqNbFrames(10)

  ct.prepareAcq()
  ct.startAcq()

  # wait for last image (#9) ready
  lastimg = ct.getStatus().ImageCounters.LastImageReady
  while lastimg !=9:
    time.sleep(1)
    lastimg = ct.getStatus().ImageCounters.LastImageReady

  # read the first image
  im0 = ct.ReadImage(0)
