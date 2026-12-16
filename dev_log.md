# Development Log

| # | Date | Problem or Goal | Source Used | What Fixed It / What I Learned |

| 1 | 12/7/2026| Set up and run the Streamlit dashboard starterkit| Project Instructions | Created Virtual Environment, Installed Packages, Launched Streamlit dashboard |

| 2 | 12/7/2026 | Add a sorted bar chart of profit margin by subcategory | Project instructions | Added the margin bar chart, Tested the chart with the Year filter |

| 3 | 12/7/2026 | Add a customer scatterplot with a Customer Segment slicer | Project instructions | Added the income vs. lifetime spend scatterplot and placed the slicer-scope note with the chart to show which filters affect it. |

| 4 | 12/7/2026 | Add a choropleth map of revenue per 1,000 residents | Project instructions | Added the state choropleth map using revenue per 1,000 residents and tested the filters to confirm the map updated. |

| 5 | 12/7/2026 | Improve the dashboard layout and readability | Project instructions | The map was too small when it was placed beside the bar chart, so I changed the layout to display the bar chart and map full width. |

| 6 | 12/7/2026 | Fix the Reset Filters button | Project instructions  | The reset button changed the data but did not visually reset the slicers. I changed the session-state values so all five slicers returned to their default selections. |

| 7 | 12/7/2026 | Test the dashboard with an empty filter selection | Project instructions | Removed all selections from the Year slicer and confirmed that the dashboard displayed a warning message instead of crashing. |

| 8 | 12/7/2026 | Test the master table and CSV download | Project instructions | Changed the Region filter and confirmed that the table updated to show only matching rows. I also tested the CSV download and confirmed that it downloaded successfully. |

| 9 | 12/7/2026 | Validate dashboard values against the workbook | Project instructions and Excel workbook | Compared dashboard values with the Transactions sheet in Excel. Revenue matched the Excel total of $14,014,268.21, Orders matched the 30,000 transaction rows, and Profit was also checked against the workbook. |

| 10 | 12/7/2026 | Test the dashboard filters and reset button | Project instructions | Tested the Year filter and confirmed that the charts and map changed with the selection. I also confirmed that Reset Filters restored all five slicers to their default selections. |

| 11 | 12/8/2026 | Keep the Reset Filters button available when there is an empty selection | Streamlit Documentation | The empty-selection check used st.stop(), which prevented the Customer Segment slicer and Reset Filters button from appearing. I moved both above the empty-selection check and corrected the indentation so the reset button remains available. |