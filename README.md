# QA-DSA---42--Remove_nth_node_From_End_senitial_LinkedList

var removeNthFromEnd = function(head, n) {
    let sentiel =new ListNode();
    sentiel.next=head

    let length=0
    while(head){
        head=head.next
        length=length+1
    }

    let prevPos =length-n
    let prev = sentiel
    for(let i=0;i<prevPos;i++){
        prev=prev.next
    }
    prev.next= prev.next.next
    return sentiel.next
};
