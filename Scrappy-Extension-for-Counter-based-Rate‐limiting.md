# Scrappy Extension for Counter based Rate-limiting
Although Scrappy is one of the **periodic** k-TAA,  
we can easily extend Scrappy to make it work as k-TAA.　　

### Before(Original Scrappy):
This works by setting parameters as follows:  

Sign
: $\sigma = \texttt{DAA\\_Sign}(\texttt{origin} || t, ...)$

Verify
: $0|1 = \texttt{DAA\\_Verify}(\sigma, \texttt{origin} || t, ...)$


where 
- $\texttt{origin}$ is the origin
- t is time-windows

### After(Extended Scrappy):

Sign
: Either one
- $\sigma = \texttt{DAA\\_Sign}(\texttt{origin} || t', ...)$ 
- $\sigma = \texttt{DAA\\_Sign}(\texttt{origin} || t || t', ...)$

Verify
: Either one
- $0|1 = \texttt{DAA\\_Verify}(\sigma, \texttt{origin} || t', ...)$ 
- $0|1 = \texttt{DAA\\_Verify}(\sigma, \texttt{origin} || t || t', ...)$

where 
- $\texttt{origin}$ is the origin
- $t'$ is the random number shorter than $k$ and not used before
- $t$ is time-windows
- $k$ is the max of rate-limit

# Privacy Consideration

The verifier may attempt to track users by the $t'$.  
E.g., a verifier tries to track users by remaining choices.  

However, the verifier cannot do this.  
This is because the verifier cannot know the remaining choice for the following reasons:

- By random selection of $t'$, verifier cannot infer the $t'$.
- By Scrappy's unlinkability, the verifier cannot know the remaining choise $t$ because it requires user tracking.  
(Conversely, to know this, the verifier would need to track users with another scheme.)

### Remarks

This is just Kosei Akama's opinion and does not represent our team.