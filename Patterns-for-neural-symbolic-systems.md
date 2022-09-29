Hets features a logic **NeSyPatterns** that provides a pattern language for the specification of neural-symbolic systems.
Support for this logic is still under development. A parser, a printer, static analysis and comuptation of colimits as well as an initial visulation have been developed; some debugging is currently taking place.

How to use it. Consider the following [DOL](https://dol-omg.org/) text from the paper below:
```
%prefix( : <https://ontohub.org/meta/> )%

logic NeSyPatterns    
pattern Model = data NeSyPatterns.omn
  Model;
end
pattern Train = data NeSyPatterns.omn
  Symbol -> Training -> Model;
end
pattern SemanticDeduction = data NeSyPatterns.omn
  Symbol -> d : Deduction -> Symbol;
  Semantic_Model -> d : Deduction; 
end
view R1 : Model to Train =
  Model |-> Model
end
view R2 : Model to SemanticDeduction =
  Model |-> Semantic_Model
end
network N =
  Train, SemanticDeduction, R1, R2
end
pattern SemanticGenerateAndTrain =
  combine N
end
```
Either
* store the into a file, say `pattern.dol`, [install Hets](https://hets.eu), and call `hets -g pattern.dol`. This will show a graph of different patterns. Right-click on the node at the bottom, and select Taxonomy graphs, then Concept graph. This will display the combined pattern as specified by `SemanticGenerateAndTrain`.
* Alternatively, paste the above text into [the Hets online page](https://rest.hets.eu). Then, the graph of patterns will be displayed. You can click on the node at the bottom and get a textual representation of the combined pattern. (However, there is no display of the individual patterns yet.)

### References
* M. van Bekkum, M. de Boer, F. van Harmelen, A. Meyer-Vitali, A. ten Teije, [Modular design patterns for hybrid learning and reasoning systems](https://doi.org/10.1007/s10489-021-02394-3), Appl. Intell. 51 (2021) 6528–6546.
* Till Mossakowski, [Modular design patterns for neural-symbolic integration: refinement and combination](http://ceur-ws.org/Vol-3212/paper14.pdf).
In: A. d'Avila Garcez and E. Jiménez-Ruiz, editors, 16th International Workshop on Neural-Symbolic Learning and Reasoning (NeSy), volume 3212, series CEUR Workshop proceedings, pages 192-201. 2022. 
