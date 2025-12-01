# DISCRETE-PROJECT
Computational Discrete Analysis Framework
Project Overview
You will build an integrated application called CDAF (Computational Discrete Analysis
Framework) that validates mathematical structures, computes relational properties, and executes
advanced graph algorithms. The system consists of three interconnected modules that share data
structures and constraints.
QUESTION 1: Advanced Set Theory & Predicate Logic
Module 1.1: Enhanced Set Data Structure
Implement a complete DiscreteSet<T> class template from scratch. Do not use std::set,
std::unordered_set, or any STL set containers.
Requirements:
 Internal storage using a custom dynamic array implementation
 Maintain elements in sorted order for efficient operations
 Implement the following core methods:
o add(T element) - no duplicates allowed
o delete_element(T element)
o member(T element) - O(log n) required
o size() - returns cardinality
o empty()
o clear_all()
Set Operations (must return new DiscreteSet objects):
 set_union(const DiscreteSet<T>& other)
 set_intersection(const DiscreteSet<T>& other)
 set_difference(const DiscreteSet<T>& other) - returns A \ B
 symmetric_diff(const DiscreteSet<T>& other)
 is_subset(const DiscreteSet<T>& other)
 is_strict_subset(const DiscreteSet<T>& other)
 powerset() - returns DiscreteSet<DiscreteSet<T>>
 cartesian_prod(const DiscreteSet<T>& other) - returns set of ordered pairs
Example Usage (Helpful Reference):
Custom I/O Format:
Module 1.2: Predicate & Quantifier Engine
Implement a PredicateEngine class that evaluates logical statements over
your DiscreteSet implementation.
Requirements:
Define predicate type:
Core Functions:
 forall(const DiscreteSet<T>& universe, LogicalPredicate<T> P) → bool
Returns true if P(x) holds for EVERY x in universe
 exists(const DiscreteSet<T>& universe, LogicalPredicate<T> P) → bool
Returns true if P(x) holds for AT LEAST ONE x in universe
 exists_unique(const DiscreteSet<T>& universe, LogicalPredicate<T> P) → bool
Returns true if P(x) holds for EXACTLY ONE x in universe
Nested Quantifiers:
Quantifier Negation Verification: Implement functions that verify the logical equivalences:
 verify_not_forall_equals_exists_not(const DiscreteSet<T>& universe,
LogicalPredicate<T> P)
 verify_not_exists_equals_forall_not(const DiscreteSet<T>& universe,
LogicalPredicate<T> P)
Both should return true if the equivalence holds.
Module 1.3: Graph Constraint Set Builder
This module generates constraint sets that will be passed to Question 2's graph algorithms.
Purpose: Compute sets of nodes that must be excluded or must be included based on complex set
operations.
Requirements:
Implement class GraphConstraintBuilder:
Integration Point: The mandatory_nodes will be fed into Question 2's MST algorithm as required
vertices.
QUESTION 2: Graph Algorithms & Analysis
Module 2.1: Hybrid Graph Representation
Implement a NetworkGraph class that simultaneously maintains adjacency matrix and adjacency
list.
Class Structure:
Property Report Format:
Module 2.2: Minimum Spanning Tree with Matrix
Implement Kruskal's algorithm using the adjacency matrix representation only.
Function Signature:
Algorithm Constraints:
1. Use Union-Find (Disjoint Set Union) data structure
2. All vertices in mandatory_vertices MUST appear in the final MST
3. If the graph is disconnected and cannot include all mandatory vertices, return success =
false
4. Extract edge list from adjacency matrix, sort by weight
5. Start building the MST to ensure root_vertex is included first
Output Format:
Integration: Receives DiscreteSet<int> from Module 1.3's compute_mandatory_nodes().
Module 2.3: Shortest Path with List Representation
Implement Dijkstra's algorithm using the adjacency list representation only.
Function Signature:
Output Format (must be exact):
If no path exists:
Example for Testing:
QUESTION 3: Relations, Functions & Framework Integration
Module 3.1: Binary Relation Analyzer
Implement a BinaryRelation class for analyzing relations on discrete sets.
Class Structure:
Example for Testing (Helpful Reference):
Wait, but we also need reflexive pairs for full symmetry verification. Let me double-check:
symmetry only requires that IF (a,b) is in R, THEN (b,a) is in R. Reflexivity is separate. So yes,
the above is symmetric.
Module 3.2: Function Properties Analyzer
Implement a DiscreteFunction class representing functions between discrete sets.
Class Structure:
Module 3.3: Framework Integration Controller
This module integrates all three questions into a unified system.
Class Structure:
Configuration File Format:
Integration Workflow in execute_full_analysis():
1. Parse configuration file and populate all data structures
2. Use Module 1.3 to compute mandatory_nodes from critical_infrastructure, high_traffic,
and redundancy_nodes
3. Feed mandatory_nodes to Module 2.2's kruskals_mst()
4. Analyze all relations using Module 3.1
5. Verify if the graph's edge structure forms a valid partial order relation
6. Use predicates from Module 1.2 to check graph properties (e.g., "Does there exist a node
with degree > 4?")
7. Generate integrated report combining all analyses
Final Integration Test Case (VERSION B)
Input Configuration File (test_input_b.txt):
