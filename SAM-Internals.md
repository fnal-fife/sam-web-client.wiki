# SAM Internals

## SAM Development - status and plans

SAM Status Reports at: https://cdcvs.fnal.gov/redmine/documents/671

SAM project meetings at:
https://sharepoint.fnal.gov/org/scd/fife/samProjectMeeting/default.aspx

A list, not in any particular order, of current and future development
can be found at:  
https://cdcvs.fnal.gov/redmine/projects/sam-main/wiki/Currentfuture\_

## SAM History

SAM has a long evolution from 1998 to the present. SAM started as a D0
project, then was deployed to CDF in 2003. When storage systems were
fragile, the SAM layer provided needed throttling and protection.
Reliability and scalability continue to be important.

Around 2004, early sites in US, Europe and Brazil wrote their own
middleware while standard middleware was maturing. This required a large
effort to maintain and operate. The lesson learned was to migrate to
standard tools when they mature. It's better when someone else maintains
and operates the tools.

SAM used to have a heavyweight client implementation which made
integration with experiment frameworks difficult. SAM now uses
lightweight HTTP REST. REST (Representational state transfer) is an
architectural style with coordinated architectural constraints applied
to components, connectors, and data elements, within a distributed
hypermedia system. REST ignores the details of component implementation
and protocol syntax to focus on the roles of components, the constraints
upon their interaction with other components, and their interpretation
of significant data elements.

HTTP REST allows use of standard Grid Public Key Infrastructures (PKI)
authentication methods. The use of simpler interfaces implemented using
a familiar protocol enables a loose coupling between SAM and Grid
components such as job submission and storage, making it possible to
interoperate with other services, if required.

## References

1.  A Data Handling System for Modern and Future Fermilab Experiments
    at:
    https://indico.cern.ch/event/214784/session/5/contribution/440/material/slides/0.pdf
2.  A description (from 2011) of new SAM interfaces at:
    http://uscms-docdb.fnal.gov/cgi-bin/RetrieveFile?docid=4325;filename=samweb_samfs.pdf;version=1
3.  Intensity Frontier (from 2010) Computing Model and GRID Tools
    requirements and design documents at:
    http://uscms-docdb.fnal.gov/cgi-bin/ShowDocument?docid=4082
4.  Paper on SAMGrid Integration of SRMs at:
    http://www.dcache.org/manuals/chep04/chep04.robert.paper.pdf
