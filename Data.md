Help on module dataTools.data._global in dataTools.data:

NAME
    dataTools.data._global - Class definitions for data import and analysis from various sources.

DESCRIPTION
    @Author: Sophie Bauchinger, IAU
    @Date: Fri Apr 28 14:13:28 2023

CLASSES
    class ModelDataMixin
    
    class GlobalData
     |  GlobalData(years, grid_size=5, count_limit=5, **kwargs)
     |  
     |  Contains global datasets with longitude/latitude for each datapoint.
     |  
     |  Attributes:
     |      years(List[int]) : years included in the stored data
     |      source (str) : source of the input data, e.g. 'Caribic'
     |      grid_size (int) : default grid size for binning
     |      status (dict) : stores information on operations that change the stored data
     |  
     |  Methods:
     |  
     |  --- AnalysisMixin
     |      get_shared_indices(tps, df)
     |          Find timestamps that all tps coordinates have valid data for
     |      remove_non_shared_indices(inplace, **kwargs)
     |          Remove data points where not all tps coordinates have data
     |      detrend_substance(substance, ...)
     |          Remove trend wrt. 2005 Mauna Loa from substance, then add to data
     |      detrend_all
     |          Call detrend_substances on all available substances
     |      filter_extreme_events(**kwargs)
     |          Filter for tropospheric data, then remove extreme events
     |  
     |  --- ModelDataMixin
     |      get_clams_data(met_dir, save_ds, recalculate)
     |          Creates dataframe for ERA5 / CLaMS data from netcdf files. 
     |      calc_coordinates(**kwargs)
     |          Calculate additional coordinates as specified through .var1 and .var2.
     |  
     |  --- TropopauseMixin
     |      n2o_filter(**kwargs)
     |          Use N2O data to create strato/tropo reference for data
     |      create_df_sorted(**kwargs)
     |          Use all chosen tropopause definitions to create strato/tropo reference
     |      calc_ratios(group_vc=False)
     |          Calculate ratio of tropo/strato datapoints
     |  
     |  --- BinningMixin
     |      binned_1d(subs, **kwargs)
     |          Bin substance data over latitude
     |      binned_2d(subs, **kwargs)
     |          Bin substance data on a longitude/latitude grid
     |  
     |  --- SelectionMixin
     |      sel_year(*years)
     |          Remove all data not in the chosen years
     |      sel_latitude(lat_min, lat_max)
     |          Remove all data not in the chosen latitude range
     |      sel_eqlat(eql_min, eql_max)
     |          Remove all data not in the chosen equivalent latitude range
     |      sel_season(season)
     |          Remove all data not in the chosen season
     |      sel_flight(flights)
     |          Remove all data that is not from the chosen flight numbers
     |      sel_atm_layer(atm_layer, **kwargs)
     |          Remove all data not in the chosen atmospheric layer (tropo/strato)
     |      sel_tropo()
     |          Remove all stratospheric datapoints
     |      sel_strato()
     |          Remove all tropospheric datapoints
     |  
     |  Method resolution order:
     |      GlobalData
     |      dataTools.data.mixin_selection.SelectionMixin
     |      dataTools.data.mixin_analysis.BinningMixin
     |      dataTools.data.mixin_analysis.TropopauseSorterMixin
     |      dataTools.data.mixin_analysis.AnalysisMixin
     |      ModelDataMixin
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  __add__(self, glob_obj)
     |      Combine two GlobalData objects into one. Keep only main dataframes.
     |  
     |  __init__(self, years, grid_size=5, count_limit=5, **kwargs)
     |      years: array or list of integers
     |      grid_size: int
     |      v_limits: tuple
     |  
     |  create_df(self)
     |      Require existance of dataframe creation method for child classes.
     |  
     |  create_tp_coords(self) -> pandas.core.frame.DataFrame
     |      Add calculated relative / absolute tropopause values to .met_data
     |  
     |  get_coords(self, **coord_kwargs) -> list
     |      Returns all coordinates that fit the specified parameters and exist in self.df
     |  
     |  get_substs(self, **subs_kwargs) -> list
     |      Returns all substances that fit the specified parameters and exist in self.df
     |  
     |  get_tps(self, **tp_kwargs) -> list
     |      Returns a list of vertical dynamic coordinates that fulfill conditions in tp_kwargs.
     |  
     |  get_var_data(self, var, **kwargs) -> <built-in function array>
     |      Returns variable data including from geometry columns. 
     |      Args: 
     |          var (dcts.Coordinate, dcts.Substance)
     |          key df (pd.DataFrame): Data from this dataframe will be returned. Optional.
     |  
     |  get_var_lims(self, var, bsize=None, **kwargs) -> tuple[float]
     |      Returns outer limits based on variable data and (optional) bin size. 
     |      Args: 
     |          var (dcts.Coordinate, dcts.Substance)
     |          bsize (float): Bin size. Optional. 
     |          databased (bool): Toggle calculating limits from available data. Default True for everything but Lon/Lat. 
     |      
     |          key df (pd.DataFrame): Limits will be calculated from data in this dataframe. Optional.
     |  
     |  get_variables(self, category)
     |      Returns list of variables from chosen category with column in self.df
     |  
     |  pickle_data(self, fname: str, pdir=None)
     |      Save data dictionary using dill.
     |  
     |  set_tps(self, **tp_kwargs)
     |      Set .tps (shorthand for tropopause coordinates) in accordance with tp_kwargs.
     |  
     |  ----------------------------------------------------------------------
     |  Readonly properties defined here:
     |  
     |  coordinates
     |      Returns list of non-substance variables in self.df
     |  
     |  df
     |  
     |  flights
     |      Returns list of flights (as names or numbers) in main dataframe.
     |  
     |  met_data
     |  
     |  substances
     |      Returns list of substances in self.df
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from dataTools.data.mixin_selection.SelectionMixin:
     |  
     |  sel_LMS(self, tp=None, nr_of_bins=3, inplace: bool = False, **kwargs)
     |      Returns GlobalData object containing only lowermost stratospheric data points.
     |  
     |  sel_atm_layer(self, atm_layer: str, tp=None, inplace: bool = False, **kwargs)
     |      Create GlobalData object with strato / tropo sorting.
     |      
     |      Parameters:
     |          atm_layer (str): atmospheric layer: 'tropo' or 'strato'
     |      
     |          key tp_def (str): 'chem', 'therm' or 'dyn'
     |          key crit (str): 'n2o', 'o3'
     |          key coord (str): 'pt', 'dp', 'z'
     |          key pvu (float): 1.5, 2.0, 3.5
     |          key limit (float): pre-flag limit for chem. TP sorting
     |  
     |  sel_eqlat(self, eql_min: float, eql_max: float, model='ERA5', inplace: bool = False)
     |      Returns GlobalData object containing only data for selected equivalent latitudes
     |  
     |  sel_flight(self, flights, verbose=False, inplace: bool = False)
     |      Returns Caribic object containing only data for selected flights
     |      flight_list (int / list)
     |  
     |  sel_latitude(self, lat_min: float, lat_max: float, inplace: bool = False)
     |      Returns GlobalData object containing only data for selected latitudes
     |  
     |  sel_season(self, *seasons, inplace: bool = False)
     |      Return GlobalData object containing only pd.DataFrames for the chosen season
     |      
     |      Parameters:
     |          seasons (List[int]): list of multiple of 1,2,3,4
     |              1 - spring, 2 - summer, 3 - autumn, 4 - winter
     |  
     |  sel_strato(self, tp=None, inplace: bool = False, **kwargs)
     |      Returns GlobalData object containing only tropospheric data points.
     |  
     |  sel_subset(self, inplace: bool = False, **kwargs)
     |      Allows making multiple selections at once.
     |      
     |      Parameters:
     |          key year (list or int)
     |          key latitude (Tuple[float, float])
     |          key eqlat (Tuple[float, float])
     |          key flight (list or int)
     |          key tropo / strato (dict)
     |  
     |  sel_tropo(self, tp=None, inplace: bool = False, **kwargs)
     |      Returns GlobalData object containing only tropospheric data points.
     |  
     |  sel_year(self, *years: int, inplace: bool = False)
     |      Returns GlobalData object containing only data for selected years.
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from dataTools.data.mixin_selection.SelectionMixin:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from dataTools.data.mixin_analysis.BinningMixin:
     |  
     |  add_to_Bin3D_df(self, *binning_params, **kwargs)
     |      Create dataframe containing all precalculated Bin3DFitted instances. 
     |      
     |      Parameters: 
     |          arg binning_params (list[dcts.Substance, dcts.Coordinate, bool])
     |  
     |  bin_1d(self, var, xcoord, **kwargs) -> toolpac.calc.binprocessor.Simple_bin_1d
     |      Bin substance data in self.df onto 1D-bins of the given coordinate. 
     |      
     |      Args: 
     |          var (dcts.Substance, dcts.Coordinate)
     |          
     |          xcoord (dcts.Substance, dcts.Coordinate) - 1st bin dimension 
     |          ycoord (dcts.Substance, dcts.Coordinate) - 2nd bin dimension 
     |          
     |          key bci_3d (bp.Bin_equi3d, bp.Bin_notequi3d): 3D-Binning structure
     |          key xbsize (float): 1st dim bin size
     |          key ybsize (float): 2nd dim bin size
     |      
     |      Returns bp.Simple_bin_1d object
     |  
     |  bin_1d_seasonal(self, var, xcoord, **kwargs) -> dict[toolpac.calc.binprocessor.Simple_bin_1d]
     |      Bin substance data onto the given coordinate for each season. 
     |      Args: 
     |          subs (dcts.Substance)
     |          coord (dcts.Coordinate)
     |          
     |          key bci_1d (bp.Bin_equi1d, bp.Bin_notequi1d): 1D-binning structure
     |          key xbsize (float)
     |      
     |      Returns dictionary of bp.Simple_bin_1d objects for each season.
     |  
     |  bin_2d(self, var, xcoord, ycoord, **kwargs) -> toolpac.calc.binprocessor.Simple_bin_2d
     |      Bin substance data in self.df onto an x-y grid spanned by the given coordinates. 
     |      
     |      Args: 
     |          var (dcts.Substance, dcts.Coordinate)
     |          
     |          xcoord (dcts.Substance, dcts.Coordinate) - 1st bin dimension 
     |          ycoord (dcts.Substance, dcts.Coordinate) - 2nd bin dimension 
     |          
     |          key bci_2d (bp.Bin_equi2d, bp.Bin_notequi2d): 2D-Binning structure
     |          key xbsize (float): 1st dim bin size
     |          key ybsize (float): 2nd dim bin size
     |          key lognorm_fit (bool): Toggle fitting a lognorm distr. to the binned data. Default True
     |      
     |      Returns bp.Simple_bin_2d object or tools.Bin2DFitted object
     |  
     |  bin_2d_seasonal(self, var, xcoord, ycoord, **kwargs) -> dict[toolpac.calc.binprocessor.Simple_bin_2d]
     |      Seasonal binning of var along xyz coordinates.
     |  
     |  bin_3d(self, var, xcoord, ycoord, zcoord, **kwargs) -> toolpac.calc.binprocessor.Simple_bin_3d
     |      Bin variable data onto a 3D-grid given by z-coordinate / (equivalent) latitude / longitude. 
     |      
     |      Args: 
     |          var (dcts.Substance, dcts.Coordinate)
     |          
     |          xcoord (dcts.Substance, dcts.Coordinate) - 1st bin dimension 
     |          ycoord (dcts.Substance, dcts.Coordinate) - 2nd bin dimension 
     |          zcoord (dcts.Substance, dcts.Coordinate) - 3rd bin dimension 
     |          
     |          key bci_3d (bp.Bin_equi3d, bp.Bin_notequi3d): 3D-Binning structure
     |          key xbsize (float): 1st dim bin size
     |          key ybsize (float): 2nd dim bin size
     |          key zbsize (float): 3rd dim bin size
     |          key lognorm_fit (bool): Toggle fitting a lognorm distr. to the binned data. Default True
     |      
     |      Returns a Simple_bin_2d object or tools.Bin3DFitted object including LogNorm distribution fits.
     |  
     |  bin_3d_seasonal(self, var, xcoord, ycoord, zcoord, **kwargs) -> dict[toolpac.calc.binprocessor.Simple_bin_3d]
     |      Seasonal binning of var along xyz coordinates.
     |  
     |  bin_LMS(self, var, tp, df=None, nr_of_bins=3, **kwargs) -> toolpac.calc.binprocessor.Simple_bin_3d
     |      Bin data onto lon-lat-tp grid, then return only the lowermost stratospheric bins. 
     |      
     |      Args: 
     |          var (dcts.Substance|dcts.Coordinate): Variable data to bin
     |          tp (dcts.Coordinate): Tropopause Definition used to select LMS data
     |      
     |          df (pd.DataFrame): Stratospheric dataset (filtered using TP). Optional
     |          nr_of_bins (int): Max nr. of bins over the tropopause that should be returned
     |      
     |          key bci_3d(bp.Bin_equi3d, bp.Bin_notequi3d): Binned data
     |          key zbsize (float): Size of vertical bins
     |      
     |      Returns bp.Simple_bin_3d object
     |  
     |  extract_attr(self, data_dict, bin_attr)
     |      Returns data_dict with bin_attr dimension removed.
     |  
     |  get_Bin3D_dict(self, var, zcoord, eql, **kwargs) -> tuple[dict[dataTools.tools.Bin3DFitted]]
     |      Returns tuple of Bin3DFitted instances for the given parameters.
     |  
     |  get_data_2d_dicts(self, var, xcoord, ycoord, bin_attr=None, **kwargs) -> tuple[dict, dict]
     |      Get strato/tropo dictionary with binned 2D variables bin_attr data using given coords for all tps. 
     |      
     |      Parameters: 
     |          var (dcts.Substance|dcts.Coordinate): Data to be binned
     |          x/ycoord (dcts.Coordinate): x- and y-coordinates for 2D binning
     |          
     |          bin_attr (str): e.g. vmean|vstdv|rvstd. Optional
     |              if None, the dictionary contains data on all available variables
     |          
     |          key x/ybsize: Bin size of x/y-coordinate
     |          
     |      Returns two dictionaries of the form {tp : DATA}.
     |  
     |  get_data_3d_dicts(self, var, zcoord, eql, bin_attr=None, **kwargs) -> tuple[dict, dict]
     |      Extract specific attributes from Bin3D dictionaries. 
     |      
     |      Parameters:
     |          var (dcts.Substance|dcts.Coordinate): Data to be binned
     |          x/y/z coord (dcts.Coordinate): x/y/z-coordinates for 2D binning
     |      
     |          bin_attr (str): e.g. vmean|vstdv|rvstd. Optional
     |              if None, the dictionary contains data on all available variables
     |      
     |      Returns data dictionaries such that {tp_col : np.ndarray}
     |  
     |  get_seasonal_2d_dict(self, var, xcoord, ycoord, bin_attr=None, **kwargs) -> tuple[dict, dict]
     |      Get seasonal 2D binned data for strato/tropo for all TPs. 
     |      
     |      Parameters: 
     |          var (dcts.Substance|dcts.Coordinate): Data to be binned
     |          x/ycoord (dcts.Coordinate): x- and y-coordinates for 2D binning
     |      
     |          bin_attr (str): e.g. vmean|vstdv|rvstd. Optional
     |              if None, the dictionary contains data on all available variables
     |          
     |          key x/ybsize: Bin size of x/y-coordinate
     |      
     |      Returns two dictionaries with bin_attr values in the form of {tp: {s : DATA}}.
     |  
     |  get_seasonal_3d_dict(self, var, xcoord, ycoord, zcoord, bin_attr=None, **kwargs) -> tuple[dict, dict]
     |      Get seasonal 3D binned data for strato/tropo for all TPs. 
     |      
     |      Parameters: 
     |          var (dcts.Substance|dcts.Coordinate): Data to be binned
     |          x/ycoord (dcts.Coordinate): x- and y-coordinates for 2D binning
     |      
     |          bin_attr (str): e.g. vmean|vstdv|rvstd. Optional
     |              if None, the dictionary contains data on all available variables
     |          
     |          key x/ybsize: Bin size of x/y-coordinate
     |      
     |      Returns two dictionaries with bin_attr values in the form of {tp: {s : DATA}}.
     |  
     |  make_Bin3D(self, var, zcoord, eql, **kwargs)
     |      Create Bin3DFitted instances for tropospheric data sorted with each tps. 
     |      
     |      Parameters: 
     |          var (dcts.Substance)
     |          zcoord (dcts.Coordinate): Vertical coordinate used for binning
     |          eql (bool): Use equivalent latitude instead of latitude
     |          
     |          key bci_3d (bp.Bin_equi3d, bp.Bin_notequi3d): 3D-Binning structure
     |          key *(xbsize, ybsize, zbsize) (float): Binsize for x/y/z dimensions. Optional
     |      
     |      Returns stratospheric, tropospheric 3D-bin dictionaries keyed by tropopause definition.
     |  
     |  make_bci(self, xcoord, ycoord=None, zcoord=None, **kwargs)
     |      Create n-dimensional binclassinstance using standard coordinate limits / bin sizes. 
     |      
     |      Args: 
     |          *coord (dcts.Coordinate)
     |          
     |          key *bsize (float): Size of the bin
     |          key *bmin, *bmax (float): Outer bounds for bins. Optional 
     |          
     |      Returns Bin_equi*d binning structure for all given dimensions.
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from dataTools.data.mixin_analysis.TropopauseSorterMixin:
     |  
     |  calculate_average_distange_to_tropopause(self, tps)
     |      Calculate the average distance of measurements around the tropopause.
     |  
     |  create_df_sorted(self, save=True, **kwargs) -> pandas.core.frame.DataFrame
     |      Create basis for strato / tropo sorting with any TP definitions fitting the criteria.
     |      If no kwargs are specified, df_sorted is calculated for all possible definitions
     |      df_sorted: index(datetime), strato_{col_name}, tropo_{col_name} for all tp_defs
     |      
     |      Parameters: 
     |          key verbose (bool): Make the function more talkative
     |  
     |  n2o_baseline_filter(self, **kwargs) -> pandas.core.frame.DataFrame
     |      Filter strato / tropo data based on specific column of N2O mixing ratios. 
     |      Args: 
     |          save_n2o_baseline (bool): Create self.data['n2o_baseline']. Default True
     |  
     |  o3_baseline_filter(self, **kwargs) -> pandas.core.frame.DataFrame
     |      Use climatology of Ozone from somewhere (?) - seasonality? - and use as TP filter.
     |  
     |  o3_filter_lt60(self) -> pandas.core.frame.DataFrame
     |      Flag ozone mixing ratios below 60 ppb as tropospheric.
     |  
     |  rms_seasonal_vstdv(self, subs, coord, **kwargs) -> pandas.core.frame.DataFrame
     |      Root mean squared of seasonal variability in 1D bins for given substance and tp. 
     |      Args: 
     |          subs (dcts.Substance)
     |          coord (dcts.Coordinate)
     |      
     |          key bci_1d (bp.Bin_equi1d, bp.Bin_notequi1d): 1D-binning structure
     |          key xbsize (float): Bin-size for coordinate
     |          
     |      Returns dataframe with rms_vstdv, rms_rvstd, + seasonal vstdv, rvstd, vcount
     |  
     |  strato_tropo_stdv(self, subs, tps=None, **kwargs) -> pandas.core.frame.DataFrame
     |      Calculate overall variability of stratospheric and tropospheric air (not binned). 
     |      
     |      Parameters: 
     |          subs (dcts.Substance)
     |          tps (list[dcts.Coordinate])
     |          
     |          key seasonal (bool): additionally calculate seasonal variables 
     |      
     |      Returns a dataframe with 
     |          columns:  tropo/strato + stdv/mean/rstv 
     |          index: tropopause definitions (+ _season if seasonal)
     |  
     |  tropo_strato_ratios(self, filter='only_shared', **kwargs) -> tuple[pandas.core.frame.DataFrame]
     |      Calculates the ratio of tropospheric / stratospheric datapoints for the given tropopause definitions.
     |      
     |      Args: 
     |          tps (list[dcts.Coordinate]): Tropopause definitions to calculate ratios for
     |          filter (str): only_shared | only_non_shared | None
     |      
     |      Returns a dataframe with tropospheric (True) and stratospheric (False) flags per TP definition.
     |  
     |  unambiguously_sorted_indices(self, tps) -> tuple[pandas.core.indexes.base.Index, pandas.core.indexes.base.Index]
     |      Get indices of datapoints that are identified consistently as tropospheric / stratospheric.
     |  
     |  ----------------------------------------------------------------------
     |  Readonly properties inherited from dataTools.data.mixin_analysis.TropopauseSorterMixin:
     |  
     |  df_sorted
     |      Bool dataframe indicating Troposphere / Stratosphere sorting of various coords
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from dataTools.data.mixin_analysis.AnalysisMixin:
     |  
     |  detrend_all(self, verbose=False)
     |      Add detrended data wherever possible for all available substances.
     |  
     |  detrend_substance(self, subs, **kwargs) -> tuple[pandas.core.frame.DataFrame, numpy.ndarray]
     |      Remove multi-year linear trend from substance wrt. free troposphere measurements from main dataframe.
     |      
     |      Re-implementation of C_tools.detrend_subs. 
     |      
     |      Parameters:
     |          subs (Substance): Substance to detrend
     |      
     |          key loc_obj (LocalData): free troposphere data, defaults to Mauna_Loa. Optional
     |          key save (bool): adds detrended values to main dataframe. Optional, default True
     |          key plot (bool): show original, detrended and reference data. Optional
     |          key note (str): add note to plot. Optional
     |          
     |          Returns the polyfit trend parameters as array.
     |  
     |  filter_extreme_events(self, plot_ol=False, **tp_kwargs)
     |      Returns only tropospheric background data (filter out tropospheric extreme events)
     |      1. tp_kwargs are used to select tropospheric data only (if object is not already purely tropospheric)
     |      2. For each substance in the dataset, extreme 
     |       
     |      Filter out all tropospheric extreme events.
     |      
     |      Returns new Caribic object where tropospheric extreme events have been removed.
     |      Result depends on tropopause definition for tropo / strato sorting.
     |      
     |      Parameters:
     |          key tp_def (str): 'chem', 'therm' or 'dyn'
     |          key crit (str): 'n2o', 'o3'
     |          key vcoord (str): 'pt', 'dp', 'z'
     |          key pvu (float): 1.5, 2.0, 3.5
     |          key limit (float): pre-flag limit for chem. TP sorting
     |      
     |          key ID (str): 'GHG', 'INT', 'INT2'
     |          key verbose (bool)
     |          key plot (bool)
     |          key subs (str): substance for plotting
     |  
     |  get_shared_indices(self, tps=None, df=False)
     |      Make reference for shared indices of chosen tropopause definitions.
     |  
     |  remove_non_shared_indices(self, inplace=True, **kwargs)
     |      Returns a class instances with all non-shared indices of the given tps filtered out.
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from ModelDataMixin:
     |  
     |  calc_coordinates(self, **kwargs)
     |      Calculate coordinates as specified through .var1 and .var2.
     |  
     |  get_clams_data(self, met_pdir=None, save_ds=False, recalculate=False) -> pandas.core.frame.DataFrame
     |      Creates dataframe for CLaMS data from netcdf files.
     |  
     |  get_met_data(self)
     |      Require existance of dataframe creation method for child classes.
    
    class ModelDataMixin(builtins.object)
     |  Import / Calculate new dataframes  
     |  
     |  Methods: 
     |      get_clams_data(met_dir, save_ds, recalculate)
     |          Creates dataframe for ERA5 / CLaMS data from netcdf files. 
     |      calc_coordinates(**kwargs)
     |          Calculate additional coordinates as specified through .var1 and .var2.
     |  
     |  Methods defined here:
     |  
     |  calc_coordinates(self, **kwargs)
     |      Calculate coordinates as specified through .var1 and .var2.
     |  
     |  get_clams_data(self, met_pdir=None, save_ds=False, recalculate=False) -> pandas.core.frame.DataFrame
     |      Creates dataframe for CLaMS data from netcdf files.
     |  
     |  get_met_data(self)
     |      Require existance of dataframe creation method for child classes.
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

FUNCTIONS
    outline()
        Helper function to add outline to lines in plots.

DATA
    units = <pint.registry.ApplicationRegistry object>

FILE
    c:\users\sophie_bauchinger\documents\github\datatools\datatools\data\_global.py