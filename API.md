# Messages
**play** C > S  
card  

**played** S > Cs  
p1, p2, card  

**take** C > S  

**taken** S > Cs  
p

**redirect** C > S  
card

**redirected** S > Cs  
p1, p2, card

**pass** C > S  

**passed** S > Cs  
p

**drawn** S > C  
[card]

**turn** S > C

**beaten** S > Cs


# Steps
1. Game cycle.  
Server - calculates current player, sends 'turn'. Player - sends 'play'.
1. Add actions.  
Player may respond with 'play', 'take' (defender) or 'pass' (attacker) action. Broadcast this actions. Send 'turn' after 'take' or last 'pass'.
1. Add cards.  
Add 'draw' message, create deck, store all cards on the server. Send cards with the messages.
1. Process cards.  
Calculate is the action possible. Output error if not.
1. Add redirects.  